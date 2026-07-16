<resultMap id="authorizedOverdraftResult" type="AuthorizedOverdraftDto">
    <result property="contractReference" column="DPS_RF_EXT_CTR"/>
    <result property="beginDate" column="DPS_DT_DEB_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"
            typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>
    <result property="endDate" column="DPS_DT_FNL_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"
            typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>
    <result property="cancellationDate" column="DPS_DT_ANN_DPS_ATR" jdbcType="DATE" javaType="java.time.LocalDate"
            typeHandler="org.apache.ibatis.type.LocalDateTypeHandler"/>
    <result property="amount" column="DPS_MT_DPS_ATR"/>
    <result property="reasonLabel" column="DPS_LB_MTF_DPS_ATR"/>
</resultMap>

<!-- Recherche des dépassements autorisés pour une référence externe de contrat donnée -->
<select id="getAuthorizedOverdraftsByContractReference" parameterType="string" resultMap="authorizedOverdraftResult">
    select TRIM(CREANCE.RF_EXT_CTR)   as DPS_RF_EXT_CTR
         , DPS.DT_DEB_DPS_ATR         as DPS_DT_DEB_DPS_ATR
         , DPS.DT_FNL_DPS_ATR         as DPS_DT_FNL_DPS_ATR
         , DPS.DT_ANN_DPS_ATR         as DPS_DT_ANN_DPS_ATR
         , DPS.MT_DPS_ATR             as DPS_MT_DPS_ATR
         , TRIM(MOTIF.LB_MTF_DPS_ATR) as DPS_LB_MTF_DPS_ATR
    from TRCD131 DPS
             inner join TRCD111 CREANCE on CREANCE.RF_CRA = DPS.RF_CRA
             left outer join TRCDP10 MOTIF on MOTIF.CD_MTF_DPS_ATR = DPS.CD_MTF_DPS_ATR
    where CREANCE.RF_EXT_CTR = #{contractReference}
</select>
