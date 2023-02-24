@Query(nativeQuery = true,
            value = "SELECT job.CD_NAC_DET " +
                            "FROM TTIE120 job " +
                            "INNER JOIN TTIE141 link ON link.NO_IDT_TIE_SJT = :id " +
                            "AND link.CD_NAT_LIE = 7 " +
                            "AND link.CD_ETA_ENR = 1 " +
                            "AND link.CD_TYP_LIE = 'ADNS' " +
                            "AND (link.DT_FNL_LIE = TO_DATE('31/12/9999','dd/MM/yy') " +
                            "OR link.DT_DEB_LIE = link.DT_FNL_LIE) " +
                            "WHERE job.NO_IDT_TIE = link.NO_IDT_TIE_OBJ"
    )
    List<String> findPMNacesWhereThirdPartyIsLinkWithCompany(@Param("id") Integer id);
	
	
	@Query(nativeQuery = true,
            value = "SELECT job.CD_NAC_DET " +
                            "FROM TTIE120 job " +
                            "INNER JOIN TCPR111 role ON role.NO_IDENTIFIANT_TIE = :id " +
                            "AND role.CD_TYPE_POUV_DISP = 2 " +
                            "AND role.CD_TYPE_FIN_MANDAT = 1 " +
                            "AND role.CD_ETAT_ENREG = 1 " +
                            "AND role.BO_MDT_DIR = 'O' " +
                            "AND (role.DT_FIN_MANDAT = '9999-12-31' " +
                            "OR role.DT_DEBUT_MANDAT = role.DT_FIN_MANDAT) " +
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
    List<String> findPMNacesWhereThirdPartyIsRepresentative(@Param("id") Integer id);