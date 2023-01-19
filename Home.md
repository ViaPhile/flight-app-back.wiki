Welcome to the flight-app-back wiki!

public void manageThirdPartyStockInTrade(int survivorId, List<Integer> duplicateIdsList, String userId, LocalDateTime updateTime) {
        //list des FDC du survivant ayant un role TITULAIRE
        List<ThirdPartyStockInTrade> survivorStockInTradeHolderList = new ArrayList<>();
        //list des FDC du survivant N'ayant PAS un role TITULAIRE
        List<ThirdPartyStockInTrade> survivorStockInTradeNotHolderList = new ArrayList<>();
        //list des FDC des doublons qui ont un role TITULAIRE
        List<ThirdPartyStockInTrade> duplicateStockInTradeHolderList = new ArrayList<>();
        //list des FDC des doublons N'ayant PAS un role TITULAIRE
        List<ThirdPartyStockInTrade> duplicateStockInTradeNotHolderList = new ArrayList<>();

        if (externalThirdPartyMapperFacade.hasHolderRole(survivorId)) {
            survivorStockInTradeHolderList = externalThirdPartyMapperFacade.retrieveThirdPartyStockInTrade(survivorId, true);
        } else {
            survivorStockInTradeNotHolderList = externalThirdPartyMapperFacade.retrieveThirdPartyStockInTrade(survivorId, false);
        }
        for (Integer id : duplicateIdsList) {
            if (externalThirdPartyMapperFacade.hasHolderRole(id)) {
                duplicateStockInTradeHolderList.addAll(externalThirdPartyMapperFacade.retrieveThirdPartyStockInTrade(id, true));
            } else {
                duplicateStockInTradeNotHolderList.addAll(externalThirdPartyMapperFacade.retrieveThirdPartyStockInTrade(id, false));
            }
        }

        if (CollectionUtils.isNotEmpty(survivorStockInTradeHolderList)) {
            // vérifie si le survivant possède un FDC Princ Priv/Prof et merge les FDC Princ Priv/Prif des doublons comme FDC Sec Priv/Prof dans le survivant
            mergeStockInTradeWhenSurvivorHasHolder(survivorId, duplicateIdsList, userId, updateTime, survivorStockInTradeHolderList, duplicateStockInTradeHolderList, duplicateStockInTradeNotHolderList);
        } else {
            //le Survivant n'a PAS de rôle TITULAIRE
            Optional<ThirdPartyStockInTrade> survivorStockInTradePriv = survivorStockInTradeNotHolderList.stream()
                    .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(PRIVATE, stockInTrade.getRelationType()))
                    .findFirst();

            Optional<ThirdPartyStockInTrade> survivorStockInTradeProf = survivorStockInTradeNotHolderList.stream()
                    .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(PROFESSIONAL, stockInTrade.getRelationType()))
                    .findFirst();

            // on verifie si l'un des doublons ayant un role titulaire a un FDC Principal/Professional
            if (CollectionUtils.isNotEmpty(duplicateStockInTradeHolderList )) {
                boolean hasDuplicatePrimaryPrivateStockInTrade = duplicateStockInTradeHolderList.stream()
                        .anyMatch(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(PRIVATE, stockInTrade.getRelationType()));

                boolean hasDuplicatePrimaryProfessionalStockInTrade = duplicateStockInTradeHolderList.stream()
                        .anyMatch(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(PROFESSIONAL, stockInTrade.getRelationType()));
                // cas PRINC PRIV
                if (hasDuplicatePrimaryPrivateStockInTrade) {
                    mergeStockInTradeWhenDuplicatesHasHolder(survivorId, userId, updateTime, duplicateStockInTradeHolderList, survivorStockInTradePriv, PRIVATE);
                } else {
                    mergeStockIntradeWhenDuplicatesHasHolderAndNonePrincipal(survivorId, userId, updateTime, duplicateStockInTradeNotHolderList, survivorStockInTradePriv, PRIVATE);
                }
                // cas PRINC PROF
                if (hasDuplicatePrimaryProfessionalStockInTrade) {
                    mergeStockInTradeWhenDuplicatesHasHolder(survivorId, userId, updateTime, duplicateStockInTradeHolderList, survivorStockInTradeProf, PROFESSIONAL);
                } else {
                    mergeStockIntradeWhenDuplicatesHasHolderAndNonePrincipal(survivorId, userId, updateTime, duplicateStockInTradeNotHolderList, survivorStockInTradeProf, PROFESSIONAL);
                }
            } else { // Aucun des doublons a un rôle Titulaire
                mergeStockInTradeWhenNoneDuplicatesHasHolder(survivorId, survivorStockInTradePriv, survivorStockInTradeProf, duplicateStockInTradeNotHolderList, updateTime, userId);
            }

        }
    }

    private void mergeStockInTradeWhenNoneDuplicatesHasHolder(final int survivorId, final Optional<ThirdPartyStockInTrade> survivorStockInTradePriv, final Optional<ThirdPartyStockInTrade> survivorStockInTradeProf, final List<ThirdPartyStockInTrade> duplicateStockInTradeNotHolderList, final LocalDateTime timestamp, final String userId) {
        List<Integer> idsList = duplicateStockInTradeNotHolderList.stream().map(ThirdPartyStockInTrade::getThirdPartyId).collect(Collectors.toList());
        // cas PRINC PRIV
        if (survivorStockInTradePriv.isPresent()) {
            // merge tous les FDC Princ Priv des doublons comme FDC SEC dans le survivant
            mergePrimaryStockInTradeAsSecondary(survivorId, idsList, userId, timestamp, PRIVATE);
        } else {
            findAndMergeMostRecentStockInTradeAsPrimary(duplicateStockInTradeNotHolderList, PRIVATE, survivorId, timestamp, userId);
        }
        // cas PRINC Prof
        if (survivorStockInTradeProf.isPresent()) {
            // merge tous les FDC Princ Priv des doublons comme FDC SEC dans le survivant
            mergePrimaryStockInTradeAsSecondary(survivorId, idsList, userId, timestamp, PROFESSIONAL);
        } else {
            findAndMergeMostRecentStockInTradeAsPrimary(duplicateStockInTradeNotHolderList, PROFESSIONAL, survivorId, timestamp, userId);
        }
    }

    private void findAndMergeMostRecentStockInTradeAsPrimary(final List<ThirdPartyStockInTrade> duplicateStockInTradeNotHolderList, final String relation, final int thirdPartySurvivor, final LocalDateTime timestamp, final String idTechnicalUser) {
        List<ThirdPartyStockInTrade> duplicatedPrincPrivList = duplicateStockInTradeNotHolderList.stream()
                .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()))
                .collect(Collectors.toList());
        Optional<java.time.LocalDateTime> mostRecentDate = duplicatedPrincPrivList.stream()
                .map(ThirdPartyStockInTrade::getUpdateTimestamp)
                .max(Comparator.naturalOrder());
        if (mostRecentDate.isPresent()) {
            Optional<ThirdPartyStockInTrade> recentDuplicatedPrincPriv = duplicatedPrincPrivList.stream()
                    .filter(stockInTrade -> stockInTrade.getUpdateTimestamp().isEqual(mostRecentDate.get()))
                    .findFirst();
            if (recentDuplicatedPrincPriv.isPresent()) {
                mergeStockInTradeAsPrincipal(recentDuplicatedPrincPriv, relation, thirdPartySurvivor, timestamp, idTechnicalUser);
            }
            if (duplicatedPrincPrivList.size() > 1) {
                duplicatedPrincPrivList.remove(recentDuplicatedPrincPriv.get());
                // merge tous les FDC Princ Priv de duplicatesStockInTradeHolderList comme FDC SEC dans le survivant
                mergePrimaryStockInTradeAsSecondary(thirdPartySurvivor, duplicatedPrincPrivList.stream().map(ThirdPartyStockInTrade::getThirdPartyId).collect(Collectors.toList()), idTechnicalUser, timestamp, relation);
            }
        }
    }

    private void mergeStockIntradeWhenDuplicatesHasHolderAndNonePrincipal(final int thirdPartySurvivor, final String idTechnicalUser, final LocalDateTime timestamp, final List<ThirdPartyStockInTrade> duplicateStockInTradeNotHolderList, final Optional<ThirdPartyStockInTrade> survivorStockInTradePriv, final String relation) {
        if (survivorStockInTradePriv.isPresent()) {
            // merge tous les FDC Princ de duplicates comme FDC SEC dans le survivant
            mergePrimaryStockInTradeAsSecondary(thirdPartySurvivor, duplicateStockInTradeNotHolderList.stream().map(ThirdPartyStockInTrade::getThirdPartyId).collect(Collectors.toList()), idTechnicalUser, timestamp, relation);
        } else {
            boolean hasPrimaryProfessionalStockInTrade = duplicateStockInTradeNotHolderList.stream()
                    .anyMatch(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()));

            if (hasPrimaryProfessionalStockInTrade) {
                Optional<ThirdPartyStockInTrade> duplicatedPrincPriv = duplicateStockInTradeNotHolderList.stream()
                        .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()))
                        .findFirst();
                // merge du FDC Princ du doublon dans le Survivant
                if (duplicatedPrincPriv.isPresent()) {
                    mergeStockInTradeAsPrincipal(duplicatedPrincPriv, relation, thirdPartySurvivor, timestamp, idTechnicalUser);
                }
                mergeOthersStockInTradeAsSecondary(duplicateStockInTradeNotHolderList, relation, duplicatedPrincPriv, thirdPartySurvivor, idTechnicalUser, timestamp);
            }
        }
    }

    private void mergeStockInTradeWhenDuplicatesHasHolder(final int thirdPartySurvivor, final String idTechnicalUser, final LocalDateTime timestamp, final List<ThirdPartyStockInTrade> duplicateStockInTradeHolderList, final Optional<ThirdPartyStockInTrade> survivorStockInTradePriv, final String relation) {
        Optional<ThirdPartyStockInTrade> duplicatePrimaryPrivateStockInTrade = duplicateStockInTradeHolderList.stream()
                .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()))
                .findFirst();
        if (duplicatePrimaryPrivateStockInTrade.isPresent()) {
            if(survivorStockInTradePriv.isPresent()) {
                String refFDC = externalThirdPartyMapperFacade.hasPrincipalStockInTrade(survivorStockInTradePriv.get().getThirdPartyId(), relation);
                if (StringUtils.isNotBlank(refFDC)) {
                    logUpdatedTable(externalThirdPartyMapperFacade.mergeFDCAsSecondary(thirdPartySurvivor, survivorStockInTradePriv.get().getThirdPartyId(), refFDC, timestamp, idTechnicalUser), UPDATE_ID_TIERS_TFDC_105);
                }
            }
            mergeStockInTradeAsPrincipal(duplicatePrimaryPrivateStockInTrade, relation, thirdPartySurvivor, timestamp, idTechnicalUser);
        }
        mergeOthersStockInTradeAsSecondary(duplicateStockInTradeHolderList, relation, duplicatePrimaryPrivateStockInTrade, thirdPartySurvivor, idTechnicalUser, timestamp);
    }

    private void mergeStockInTradeWhenSurvivorHasHolder(int survivorId, List<Integer> duplicateIdsList, String userId, LocalDateTime updateTime, List<ThirdPartyStockInTrade> survivorStockInTradeHolderList, List<ThirdPartyStockInTrade> duplicatesStockInTradeHolderList, List<ThirdPartyStockInTrade> duplicatesStockInTradeNotHolderList) {
        boolean hasPrimaryPrivateStockInTrade = survivorStockInTradeHolderList.stream()
                .anyMatch(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(PRIVATE, stockInTrade.getRelationType()));
        boolean hasPrimaryProfessionalStockInTrade = survivorStockInTradeHolderList.stream()
                .anyMatch(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(PROFESSIONAL, stockInTrade.getRelationType()));

        // cas de PRINC PRIV
        if (hasPrimaryPrivateStockInTrade) {
            // merge tous les FDC Princ de duplicates comme FDC SEC dans le survivant
            mergePrimaryStockInTradeAsSecondary(survivorId, duplicateIdsList, userId, updateTime, PRIVATE);
        } else {
            // vérifie si l'un des doublons ayant un role Titulaire a un FDC Princ
            checkIfDuplicateHasOnePrincipal(survivorId, userId, updateTime, duplicatesStockInTradeHolderList, duplicatesStockInTradeNotHolderList, PRIVATE);
        }
        //cas du PRINC PROF
        if (hasPrimaryProfessionalStockInTrade) {
            // merge tous les FDC Princ de duplicates comme FDC SEC dans le survivant
            mergePrimaryStockInTradeAsSecondary(survivorId, duplicateIdsList, userId, updateTime, PROFESSIONAL);
        } else {
            // vérifie si l'un des doublons ayant un role Titulaire a un FDC Princ Prof
            checkIfDuplicateHasOnePrincipal(survivorId, userId, updateTime, duplicatesStockInTradeHolderList, duplicatesStockInTradeNotHolderList, PROFESSIONAL);
        }
    }

    private void checkIfDuplicateHasOnePrincipal(final int survivorId, final String userId, final LocalDateTime updateTime, final List<ThirdPartyStockInTrade> duplicatesStockInTradeHolderList, final List<ThirdPartyStockInTrade> duplicatesStockInTradeNotHolderList, final String relation) {
        boolean hasDuplicatePrimaryPrivateStockInTrade = duplicatesStockInTradeHolderList.stream()
                .anyMatch(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()));

        if (hasDuplicatePrimaryPrivateStockInTrade) {
            Optional<ThirdPartyStockInTrade> duplicatedPrincPriv = duplicatesStockInTradeHolderList.stream()
                    .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()))
                    .findFirst();
            // merge du FDC Princ du doublon dans le Survivant
            if (duplicatedPrincPriv.isPresent()) {
                mergeStockInTradeAsPrincipal(duplicatedPrincPriv, relation, survivorId, updateTime, userId);
            }
            mergeOthersStockInTradeAsSecondary(duplicatesStockInTradeHolderList, relation, duplicatedPrincPriv, survivorId, userId, updateTime);
        } else {
            // vérifie si l'un des doublons n'ayant PAS un role Titulaire a un FDC Princ
            findAndMergeMostRecentStockInTradeAsPrimary(duplicatesStockInTradeNotHolderList, relation, survivorId, updateTime, userId);
        }
    }

    private void mergeOthersStockInTradeAsSecondary(final List<ThirdPartyStockInTrade> duplicatesStockInTradeHolderList, final String relation, final Optional<ThirdPartyStockInTrade> duplicatedPrincPriv, final int survivorId, final String userId, final LocalDateTime updateTime) {
        List<ThirdPartyStockInTrade> duplicatedPrincPrivList = duplicatesStockInTradeHolderList.stream()
                .filter(stockInTrade -> stockInTrade.getClientOrderLink() == 1 && StringUtils.equals(relation, stockInTrade.getRelationType()))
                .collect(Collectors.toList());

        if (duplicatedPrincPrivList.size() > 1) {
            duplicatedPrincPrivList.remove(duplicatedPrincPriv.get());
            // merge tous les FDC Princ de duplicatesStockInTradeHolderList comme FDC SEC dans le survivant
            mergePrimaryStockInTradeAsSecondary(survivorId, duplicatedPrincPrivList.stream().map(ThirdPartyStockInTrade::getThirdPartyId).collect(Collectors.toList()), userId, updateTime, relation);
        }
    }

    private void mergeStockInTradeAsPrincipal(final Optional<ThirdPartyStockInTrade> recentDuplicatedPrincPriv, final String relation, final int survivorId, final LocalDateTime updateTime, final String userId) {
        String refFDC = externalThirdPartyMapperFacade.hasPrincipalStockInTrade(recentDuplicatedPrincPriv.get().getThirdPartyId(), relation);
        if (StringUtils.isNotBlank(refFDC)) {
            logUpdatedTable(externalThirdPartyMapperFacade.mergeFDCAsPrincipal(survivorId, recentDuplicatedPrincPriv.get().getThirdPartyId(), refFDC, updateTime, userId), UPDATE_ID_TIERS_TFDC_105);
        }
    }

    private void mergePrimaryStockInTradeAsSecondary(final int survivorId, final List<Integer> duplicateIdsList, final String userId, final LocalDateTime updateTime, final String relation) {
        for (Integer id : duplicateIdsList) {
            String refFDC = externalThirdPartyMapperFacade.hasPrincipalStockInTrade(id, relation);
            if (StringUtils.isNotBlank(refFDC)) {
                logUpdatedTable(externalThirdPartyMapperFacade.mergeFDCAsSecondary(survivorId, id, refFDC, updateTime, userId), UPDATE_ID_TIERS_TFDC_105);
            }
        }
    }