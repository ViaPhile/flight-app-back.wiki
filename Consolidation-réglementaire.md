@Override
public List<ConsolidationReglementaireDTO> getAllConsolidationReglementaireForThirdParty(@Valid TieInput in) throws ArtException {
    List<ConsolidationReglementaireDTO> result = ctgFacade.getAllConsolidationReglementaireForThirdParty(in);
    List<SMTOutput> arrayListOut = pcSMTOutput.get(in.getIdTiers());

    for (ConsolidationReglementaireDTO dto : result) {
        initializeScreenFields(dto);
        
        if (CollectionUtils.isNotEmpty(arrayListOut)) {
            mapSmtToConsolidationDto(dto, arrayListOut, in.getIdTiers());
        }
    }

    return result;
}

/**
 * Initialise les champs écran avec les valeurs du DTO.
 */
private void initializeScreenFields(ConsolidationReglementaireDTO dto) {
    // Champs principaux
    dto.setEndDateScreen(dto.getEndDate());
    dto.setStartDateScreen(dto.getStartDate());

    // AEOI Status
    StatutReglementaireDTO aeoiStatus = dto.getAeoiStatus();
    aeoiStatus.setStatusAEOIEntitySubTypeScreen(aeoiStatus.getStatusAEOIEntitySubType());
    aeoiStatus.setStatusAEOIEntityTypeScreen(aeoiStatus.getStatusAEOIEntityType());

    // FATCA Signaletique PM
    FatcaSignaletiquePMDTO fatcaPm = dto.getFatcaSignaletiquePM();
    fatcaPm.setCommentScreen(fatcaPm.getComment());
    fatcaPm.setControllingPersonsScreen(fatcaPm.getControllingPersons());
    fatcaPm.setEntityInvestScreen(fatcaPm.getEntityInvest());
    fatcaPm.setGiinScreen(fatcaPm.getGiin());
    fatcaPm.setGiinSpScreen(fatcaPm.getGiinSp());
    fatcaPm.setIsUSResidentScreen(fatcaPm.getIsUSResident());
    fatcaPm.setSpecificCodeUSAScreen(fatcaPm.getSpecificCodeUSA());
    fatcaPm.setWaitingGiinScreen(fatcaPm.getWaitingGiin());

    // FATCA US Status
    FatcaStatusTiersDTO fatcaUsStatus = dto.getFatcaUsStatus();
    fatcaUsStatus.setFatcaStatusTiersScreen(fatcaUsStatus.getFatcaStatusTiers());
    fatcaUsStatus.setStatusFatcaUSEntityTypeScreen(fatcaUsStatus.getStatusFatcaUSEntityType());
}

/**
 * Mappe les SMT vers le DTO de consolidation réglementaire.
 */
private void mapSmtToConsolidationDto(ConsolidationReglementaireDTO dto, 
                                       List<SMTOutput> smtList, 
                                       Integer idTiers) {
    for (SMTOutput smt : smtList) {
        String refAtb = smt.getReferenceAttributSMT();
        String refTech = smt.getReferenceTechniqueSMT();
        
        if (refAtb == null || refTech == null) {
            continue;
        }

        if (LOGGER.isDebugEnabled()) {
            LOGGER.debug(REF_ATB, refAtb);
        }

        try {
            if (refTech.equals(dto.getReference())) {
                mapSmtToObject(dto, smt, refAtb, Boolean.TRUE);
            } else if (refTech.equals(dto.getAeoiStatus().getReference())) {
                mapSmtToObject(dto.getAeoiStatus(), smt, refAtb, Boolean.TRUE);
            } else if (refTech.equals(dto.getFatcaSignaletiquePM().getReference())) {
                mapSmtToObject(dto.getFatcaSignaletiquePM(), smt, refAtb, Boolean.TRUE);
            } else if (refTech.equals(dto.getFatcaUsStatus().getReference())) {
                mapSmtToObject(dto.getFatcaUsStatus(), smt, refAtb, Boolean.TRUE);
            }
        } catch (Exception e) {
            LOGGER.error(ERROR_MAP_SMT + dto.getReference(), e);
        }
    }
}

/**
 * Mappe une SMT vers un objet DTO (méthode générique).
 * Cette méthode factorise la logique commune de mapping des SMT.
 */
private void mapSmtToObject(Object targetDto, SMTOutput smt, String refAtb, Boolean isPM) 
        throws IllegalAccessException, NoSuchFieldException {
    
    ClField clField = getField(refAtb, isPM);
    
    if (clField == null || !clField.getCl().equals(targetDto.getClass())) {
        return;
    }

    Field field = clField.getF();
    boolean initialAccessibility = field.isAccessible();
    
    try {
        field.setAccessible(true);
        
        String fieldName = field.getName();
        Class<?> targetClass = clField.getCl();
        
        Field modifiedField = targetClass.getDeclaredField(fieldName + StringHelper.MODIFIED);
        Field validationField = targetClass.getDeclaredField(fieldName + StringHelper.VALIDATION);
        Field tooltipField = targetClass.getDeclaredField(fieldName + StringHelper.TOOLTIP);

        modifiedField.setAccessible(true);
        validationField.setAccessible(true);
        tooltipField.setAccessible(true);

        // Déplacement de la valeur réelle dans le champ modified
        Object currentValue = field.get(targetDto);
        if (currentValue != null) {
            modifiedField.set(targetDto, currentValue);
        }

        // Positionnement de l'ancienne valeur SMT
        field.set(targetDto, cast(smt.getLibelleAncienneValeurSMT(), field));

        // Gestion du statut de validation
        boolean isValidated = smt.getCodeEtatSMT().equals(SmtState.VALI.getCode());
        validationField.set(targetDto, isValidated);

        // Positionnement du tooltip
        tooltipField.set(targetDto, smt);

        // Mise à jour du flag containsSmt si nécessaire
        updateContainsSmtFlag(targetDto, targetClass, isValidated);

        // Mise à jour du flag containsEssentialData
        updateContainsEssentialDataFlag(targetDto, targetClass, smt);
        
    } finally {
        field.setAccessible(initialAccessibility);
    }
}

/**
 * Met à jour le flag containsSmt d'un DTO.
 */
private void updateContainsSmtFlag(Object dto, Class<?> dtoClass, boolean isValidated) 
        throws NoSuchFieldException, IllegalAccessException {
    
    if (isValidated) {
        return; // Pas besoin de mettre à jour si la SMT est validée
    }

    Field containsSmtField = dtoClass.getDeclaredField("containsSmt");
    containsSmtField.setAccessible(true);
    
    Boolean currentValue = (Boolean) containsSmtField.get(dto);
    if (Boolean.FALSE.equals(currentValue)) {
        containsSmtField.set(dto, Boolean.TRUE);
    }
}

/**
 * Met à jour le flag containsEssentialData d'un DTO.
 */
private void updateContainsEssentialDataFlag(Object dto, Class<?> dtoClass, SMTOutput smt) 
        throws NoSuchFieldException, IllegalAccessException {
    
    if (employeSER == null || !employeSER.contains(smt.getUtilisateurSer())) {
        return;
    }

    try {
        Field essentialDataField = dtoClass.getDeclaredField("containsEssentialData");
        essentialDataField.setAccessible(true);
        essentialDataField.set(dto, Boolean.TRUE);
    } catch (NoSuchFieldException e) {
        // Le champ n'existe pas pour ce DTO, ce n'est pas grave
        LOGGER.trace("Field containsEssentialData not found for class {}", dtoClass.getName());
    }
}
