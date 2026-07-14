private static final int SOA_CALL_PARALLELISM = 8; // à ajuster selon la capacité des services SOA en aval

private void manageAlertBloccageRole(List<Role> page) throws ArtException {
    if (CollectionUtils.isEmpty(page)) {
        return;
    }

    Map<String, List<Role>> rolesByKey = new LinkedHashMap<>();
    for (Role role : page) {
        String key = role.getIdRacine() + ":" + role.getIdTiers();
        rolesByKey.computeIfAbsent(key, k -> new ArrayList<>()).add(role);
    }

    ExecutorService executor = Executors.newFixedThreadPool(
            Math.min(SOA_CALL_PARALLELISM, rolesByKey.size()));

    try {
        List<Future<RoleAlertResult>> futures = new ArrayList<>();

        for (Map.Entry<String, List<Role>> entry : rolesByKey.entrySet()) {
            Role representative = entry.getValue().get(0); // idRacine/idTiers identiques pour tout le groupe
            Integer idRacine = representative.getIdRacine();
            Integer idTiers = representative.getIdTiers();

            futures.add(executor.submit(() -> fetchRoleAlertStatus(idRacine, idTiers)));
        }

        int i = 0;
        for (Map.Entry<String, List<Role>> entry : rolesByKey.entrySet()) {
            RoleAlertResult result;
            try {
                result = futures.get(i).get(); // propage l'exception si le thread a échoué
            } catch (ExecutionException e) {
                Throwable cause = e.getCause();
                if (cause instanceof ArtException) {
                    throw (ArtException) cause;
                }
                throw new ArtException(cause);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new ArtException(e);
            }

            for (Role role : entry.getValue()) {
                if (result.containsCoffre) {
                    role.setContainsCoffre(Boolean.TRUE);
                }
                if (result.hasActiveContract) {
                    role.setContainsCarte(Boolean.TRUE);
                }
            }
            i++;
        }

    } finally {
        executor.shutdown();
    }
}

/**
 * Résultat agrégé des deux appels SOA pour un couple idRacine/idTiers donné.
 */
private static class RoleAlertResult {
    final boolean containsCoffre;
    final boolean hasActiveContract;

    RoleAlertResult(boolean containsCoffre, boolean hasActiveContract) {
        this.containsCoffre = containsCoffre;
        this.hasActiveContract = hasActiveContract;
    }
}

/**
 * Effectue les deux appels SOA pour un couple idRacine/idTiers, de façon séquentielle
 * (ils sont indépendants l'un de l'autre mais rapides individuellement ; la parallélisation
 * se fait au niveau des couples, pas entre les deux appels d'un même couple, pour limiter
 * le nombre total de threads concurrents vers les services SOA).
 */
private RoleAlertResult fetchRoleAlertStatus(Integer idRacine, Integer idTiers) throws ArtException {
    boolean containsCoffre;
    try {
        List<SafeDepositBoxContract> contractList = servicesContractManagement.getListSafeDepositBoxContracts(
                new SafeDepositBoxContractRequest(idRacine, idTiers));
        LOGGER.info("call SOA Service Contract Management for idRacine[{}]/idTiers[{}]. Has [{}] contracts",
                idRacine, idTiers, contractList.size());
        containsCoffre = CollectionUtils.isNotEmpty(contractList);
    } catch (RsaFaultException e) {
        LOGGER.error("Une erreur est survenue lors de l'appel de servicesContractManagement sur le couple idRacine[{}]/idTiers[{}]", idRacine, idTiers);
        throw new ArtException(e);
    }

    boolean hasActiveContract;
    try {
        ActiveContractInput input = new ActiveContractInput();
        input.setIdTier(String.valueOf(idTiers));
        input.setPrimaryContractId(String.valueOf(idRacine));
        hasActiveContract = cardsService.hasActiveContract(input);
        LOGGER.info("call SOA Cards for idRacine[{}]/idTiers[{}]. Has active contract ? ->[{}]",
                idRacine, idTiers, hasActiveContract ? "Yes" : "No");
    } catch (RsaFaultException e) {
        LOGGER.error("Une erreur est survenue lors de l'appel du soa cards sur le couple idRacine[{}]/idTiers[{}]", idRacine, idTiers);
        throw new ArtException(e);
    }

    return new RoleAlertResult(containsCoffre, hasActiveContract);
}
