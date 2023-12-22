    @Query(nativeQuery = true,
            value = "SELECT  DISTINCT(job.CD_NAC_DET) " +
                            "FROM TTIE120 job " +
                            "INNER JOIN TCPR111 role ON role.NO_IDENTIFIANT_TIE = :id " +
                            "AND role.CD_TYPE_POUV_DISP = 28 " +
                            "AND role.CD_TYPE_FIN_MANDAT = 1 " +
                            "AND role.CD_ETAT_ENREG = 1 " +
                            "AND (role.DT_FIN_MANDAT = '9999-12-31' " +
                            "OR role.DT_DEBUT_MANDA
[equivalence_FEE65493B260D1DE37477A4E40AF7DBF.pdf](https://github.com/ViaPhile/flight-app-back/files/13752289/equivalence_FEE65493B260D1DE37477A4E40AF7DBF.pdf)
T = role.DT_FIN_MANDAT) " +
                            "AND job.cd_prr_acv = 'PRIN' " +
                            "INNER JOIN TCPR131 contract ON contract.NO_IDEN_CONT_PRIM = role.NO_IDEN_CONT_PRIM " +
                            "AND contract.CD_ETA_CTR_PMR = 'ACTI' " +
                            "AND contract.CD_ETAT_ENREG = 1 " +
                            "INNER JOIN TCPR111 holder ON holder.NO_IDEN_CONT_PRIM = contract.NO_IDEN_CONT_PRIM " +
                            "AND holder.CD_TYPE_POUV_DISP = 1 " +
                            "AND holder.CD_ETAT_ENREG = 1 " +
                            "AND (holder.DT_FIN_MANDAT = '9999-12-31' " +
                            "OR holder.DT_DEBUT_MANDAT = holder.DT_FIN_MANDAT) " +
                            "WHERE job.NO_IDT_TIE = holder.NO_IDENTIFIANT_TIE"
    )
    List<String> findPMNacesWhereThirdPartyIsBE(@Param("id") Integer id);