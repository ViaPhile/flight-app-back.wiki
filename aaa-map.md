`<resultMap id="authorizedOverrunReasonResult" type="AuthorizedOverrunReasonDto">`
    `<result property="code" column="DPS_CLAIM_CD_MTF_DPS_ATR"/>`
    `<result property="label" column="CLAIM_LB_MTF_DPS_ATR"/>`
`</resultMap>`

`<resultMap id="claimResult" type="ClaimDto">`
    `<result property="id" column="CLAIM_RF_CRA"/>`
    `<result property="externalContractReference" column="RF_EXT_CTR"/>`
    `<result property="claimCurrencyCode" column="CD_DEV_CRA"/>`
    `<result property="utilizedAmount" column="MT_UTI"/>`
    `<result property="utilizedAmountEuroCounterValue" column="MT_CVL_UTI"/>`
    `<result property="creditLineAmount" column="MT_LGN_CRD"/>`
    `<result property="authorizedOverrunAmount" column="MT_LGN_DPS_ATR"/>`
    `<result property="authorizedOverrunAmountEuroCounterValue" column="MT_CVL_LGN_DPS_ATR"/>`
    `<result property="authorizedOverrunStartDate" column="CLAIM_DT_DEB_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"`
            `typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>`
    `<result property="authorizedOverrunEndDate" column="CLAIM_DT_FNL_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"`
            `typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>`
    `<association property="authorizedOverrunReason" resultMap="authorizedOverrunReasonResult"/>`
    `<result property="codeEtatLogiqueContrat" column="CD_ETA_LOG_CTR"/>`
`</resultMap>`

`<resultMap id="authorizedOverdraftResult" type="AuthorizedOverdraftDto">`
    `<result property="id" column="DPS_RF_DPS_ATR"/>`
    `<result property="beginDate" column="DPS_DT_DEB_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"`
            `typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>`
    `<result property="endDate" column="DPS_DT_FNL_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"`
            `typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>`
    `<result property="cancellationDate" column="DPS_DT_ANN_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"`
            `typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>`
    `<result property="amount" column="DPS_MT_DPS_ATR"/>`
    `<result property="reasonLabel" column="DPS_LB_MTF_DPS_ATR"/>`
    `<association property="claimReference" resultMap="claimResult"/>`
`</resultMap>`

`<!-- Recherche des dépassements autorisés/non autorisés liés à un compte Optiflex -->`
`<select id="findAuthorizedOverdrafts" resultMap="authorizedOverdraftResult">`
    `select TRIM(DPS.RF_DPS_ATR)             as DPS_RF_DPS_ATR`
         `, TRIM(DPS.RF_CRA)                 as DPS_RF_CRA`
         `, DPS.DT_DEB_DPS_ATR               as DPS_DT_DEB_DPS_ATR`
         `, DPS.DT_FNL_DPS_ATR               as DPS_DT_FNL_DPS_ATR`
         `, DPS.DT_ANN_DPS_ATR               as DPS_DT_ANN_DPS_ATR`
         `, coalesce(DPS.MT_DPS_ATR, 0)      as DPS_MT_DPS_ATR`
         `, TRIM(MOTIF.LB_MTF_DPS_ATR)       as DPS_LB_MTF_DPS_ATR`
         `, TRIM(CREANCE.RF_CRA)             as CLAIM_RF_CRA`
         `, TRIM(CREANCE.RF_EXT_CTR)         as RF_EXT_CTR`
         `, TRIM(CREANCE.CD_DEV_CRA)         as CD_DEV_CRA`
         `, coalesce(CREANCE.MT_UTI, 0)              as MT_UTI`
         `, coalesce(CREANCE.MT_CVL_UTI, 0)          as MT_CVL_UTI`
         `, coalesce(CREANCE.MT_LGN_CRD, 0)          as MT_LGN_CRD`
         `, coalesce(CREANCE.MT_LGN_DPS_ATR, 0)      as MT_LGN_DPS_ATR`
         `, coalesce(CREANCE.MT_CVL_LGN_DPS_ATR, 0)  as MT_CVL_LGN_DPS_ATR`
         `, CREANCE.DT_DEB_DPS_ATR           as CLAIM_DT_DEB_DPS_ATR`
         `, CREANCE.DT_FNL_DPS_ATR           as CLAIM_DT_FNL_DPS_ATR`
         `, TRIM(CREANCE.CD_MTF_DPS_ATR)     as DPS_CLAIM_CD_MTF_DPS_ATR`
         `, TRIM(MOTIF_CLAIM.LB_MTF_DPS_ATR) as CLAIM_LB_MTF_DPS_ATR`
         `, TRIM(CREANCE.CD_ETA_LOG_CTR)     as CD_ETA_LOG_CTR`
    `from TRCD131 DPS`
             `inner join TRCD111 CREANCE on CREANCE.RF_CRA = DPS.RF_CRA`
             `left outer join TRCDP10 MOTIF on MOTIF.CD_MTF_DPS_ATR = DPS.CD_MTF_DPS_ATR`
             `left outer join TRCDP10 MOTIF_CLAIM on MOTIF_CLAIM.CD_MTF_DPS_ATR = CREANCE.CD_MTF_DPS_ATR`
    `where CREANCE.CD_ETA_LOG_CTR not in ('ARCH', 'SUSP')`
      `and CREANCE.DT_FNL_DPS_ATR &gt;= #{overdraftLimitDate, typeHandler = org.apache.ibatis.type.LocalDateTypeHandler}`
      `and CREANCE.RF_EXT_CTR = #{contractReference}`
`</select>`