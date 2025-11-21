@Test
public void testGetAllConsolidationReglementaireForThirdParty_withoutSmt_setsScreenFieldsOnly() throws Exception {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(123);

    ConsolidationReglementaireDTO dto = mock(ConsolidationReglementaireDTO.class);
    StatutReglementaireDTO aeoi = mock(StatutReglementaireDTO.class);
    FatcaSignaletiquePMDTO fatcaPm = mock(FatcaSignaletiquePMDTO.class);
    FatcaStatusTiersDTO fatcaUs = mock(FatcaStatusTiersDTO.class);

    when(dto.getAeoiStatus()).thenReturn(aeoi);
    when(dto.getFatcaSignaletiquePM()).thenReturn(fatcaPm);
    when(dto.getFatcaUsStatus()).thenReturn(fatcaUs);

    List<ConsolidationReglementaireDTO> list = Collections.singletonList(dto);
    when(ctgFacade.getAllConsolidationReglementaireForThirdParty(in)).thenReturn(list);

    // pcSMTOutput vide => pas de mapping SMT
    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.clear();

    List<ConsolidationReglementaireDTO> result =
            service.getAllConsolidationReglementaireForThirdParty(in);

    org.junit.Assert.assertSame(list, result);

    // vérifie quelques setters *Screen
    verify(dto).setEndDateScreen(dto.getEndDate());
    verify(dto).setStartDateScreen(dto.getStartDate());
    verify(aeoi).setStatusAEOIEntitySubTypeScreen(aeoi.getStatusAEOIEntitySubType());
    verify(fatcaPm).setCommentScreen(fatcaPm.getComment());
    verify(fatcaUs).setFatcaStatusTiersScreen(fatcaUs.getFatcaStatusTiers());
}


@Test
public void testGetAllConsolidationReglementaireForThirdParty_withSmtButNoRefTechMatch_noMapping() throws Exception {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(456);

    ConsolidationReglementaireDTO dto = mock(ConsolidationReglementaireDTO.class);
    StatutReglementaireDTO aeoi = mock(StatutReglementaireDTO.class);
    FatcaSignaletiquePMDTO fatcaPm = mock(FatcaSignaletiquePMDTO.class);
    FatcaStatusTiersDTO fatcaUs = mock(FatcaStatusTiersDTO.class);

    when(dto.getAeoiStatus()).thenReturn(aeoi);
    when(dto.getFatcaSignaletiquePM()).thenReturn(fatcaPm);
    when(dto.getFatcaUsStatus()).thenReturn(fatcaUs);

    // dto.getReference() ne correspondra pas au SMT
    when(dto.getReference()).thenReturn("DTO-REF");

    List<ConsolidationReglementaireDTO> list = Collections.singletonList(dto);
    when(ctgFacade.getAllConsolidationReglementaireForThirdParty(in)).thenReturn(list);

    // on met dans pcSMTOutput une SMT avec refTech différente
    SMTOutput smt = mock(SMTOutput.class);
    when(smt.getReferenceAttributSMT()).thenReturn("ANY");
    when(smt.getReferenceTechniqueSMT()).thenReturn("OTHER-REF");

    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.put(456, Collections.singletonList(smt));

    List<ConsolidationReglementaireDTO> result =
            service.getAllConsolidationReglementaireForThirdParty(in);

    org.junit.Assert.assertSame(list, result);

    // on vérifie au moins que getReference() a été appelé
    verify(dto, atLeastOnce()).getReference();
    // mais aucun setContainsSmt n'est appelé
    verify(dto, never()).setContainsSmt(Boolean.TRUE);
    verify(aeoi, never()).setContainsSmt(Boolean.TRUE);
    verify(fatcaPm, never()).setContainsSmt(Boolean.TRUE);
    verify(fatcaUs, never()).setContainsSmt(Boolean.TRUE);
}


@Test
public void testGetAllConsolidationReglementaireForThirdParty_withDtoLevelSmt_setsFlagsAndUsesEmployeSer() throws Exception {
    // spy pour pouvoir stubber getField(...)
    ServiceFacadeImpl spyService = Mockito.spy(service);

    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(789);

    // on utilise une vraie instance de DTO pour que getClass() fonctionne
    ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
    StatutReglementaireDTO aeoi = new StatutReglementaireDTO();
    FatcaSignaletiquePMDTO fatcaPm = new FatcaSignaletiquePMDTO();
    FatcaStatusTiersDTO fatcaUs = new FatcaStatusTiersDTO();

    dto.setAeoiStatus(aeoi);
    dto.setFatcaSignaletiquePM(fatcaPm);
    dto.setFatcaUsStatus(fatcaUs);
    dto.setReference("DTO-REF");
    dto.setContainsSmt(Boolean.FALSE); // pour vérifier le passage à TRUE

    List<ConsolidationReglementaireDTO> list = Collections.singletonList(dto);
    when(ctgFacade.getAllConsolidationReglementaireForThirdParty(in)).thenReturn(list);

    // SMT qui match dto.getReference()
    SMTOutput smt = mock(SMTOutput.class);
    when(smt.getReferenceAttributSMT()).thenReturn("SMT_ATTR");
    when(smt.getReferenceTechniqueSMT()).thenReturn("DTO-REF");
    when(smt.getLibelleAncienneValeurSMT()).thenReturn("OLD_VAL");
    // code état ≠ VALI => contient SMT
    when(smt.getCodeEtatSMT()).thenReturn("ENCOURS");
    when(smt.getUtilisateurSer()).thenReturn("EMP001");

    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.put(789, Collections.singletonList(smt));

    // simule un employé SER connu
    List<String> employe = new ArrayList<>();
    employe.add("EMP001");
    setStaticField(ServiceFacadeImpl.class, "employeSER", employe);

    // on fabrique un champ fictif sur le DTO (par ex. "someField") et on renvoie un ClField dessus
    // À ADAPTER : remplace "someField" par un vrai champ annoté @MappingSmt dans ton DTO
    Field field = ConsolidationReglementaireDTO.class.getDeclaredField("reference");
    ServiceFacadeImpl.ClField clField = new ServiceFacadeImpl.ClField(ConsolidationReglementaireDTO.class, field);

    // stub de getField pour renvoyer ce champ quand isPM = TRUE
    PowerMockito.doReturn(clField)
            .when(spyService, "getField", eq("SMT_ATTR"), eq(Boolean.TRUE));

    List<ConsolidationReglementaireDTO> result =
            spyService.getAllConsolidationReglementaireForThirdParty(in);

    org.junit.Assert.assertSame(list, result);
    // containsSmt doit passer à TRUE (puisqu'on a un état != VALI)
    org.junit.Assert.assertTrue(dto.getContainsSmt());

    // containsEssentialData dépend de employeSER
    org.junit.Assert.assertTrue(dto.getContainsEssentialData());
}


@Test
public void testGetAllConsolidationReglementaireForThirdParty_withAeoiStatusSmt_setsAeoiFlags() throws Exception {
    ServiceFacadeImpl spyService = Mockito.spy(service);

    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(900);

    ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
    StatutReglementaireDTO aeoi = new StatutReglementaireDTO();
    dto.setAeoiStatus(aeoi);
    aeoi.setReference("AEOI-REF");
    aeoi.setContainsSmt(Boolean.FALSE);

    dto.setFatcaSignaletiquePM(new FatcaSignaletiquePMDTO());
    dto.setFatcaUsStatus(new FatcaStatusTiersDTO());
    dto.setReference("DTO-REF");

    List<ConsolidationReglementaireDTO> list = Collections.singletonList(dto);
    when(ctgFacade.getAllConsolidationReglementaireForThirdParty(in)).thenReturn(list);

    SMTOutput smt = mock(SMTOutput.class);
    when(smt.getReferenceAttributSMT()).thenReturn("AEOI_ATTR");
    when(smt.getReferenceTechniqueSMT()).thenReturn("AEOI-REF"); // match aeoiStatus
    when(smt.getLibelleAncienneValeurSMT()).thenReturn("VAL");
    when(smt.getCodeEtatSMT()).thenReturn("ENCOURS");
    when(smt.getUtilisateurSer()).thenReturn("EMP002");

    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.put(900, Collections.singletonList(smt));

    List<String> employe = new ArrayList<>();
    employe.add("EMP002");
    setStaticField(ServiceFacadeImpl.class, "employeSER", employe);

    // champ fictif côté StatutReglementaireDTO
    // À adapter au vrai champ annoté @MappingSmt
    Field field = StatutReglementaireDTO.class.getDeclaredField("fatcaStatusTiers");
    ServiceFacadeImpl.ClField clField =
            new ServiceFacadeImpl.ClField(StatutReglementaireDTO.class, field);

    PowerMockito.doReturn(clField)
            .when(spyService, "getField", eq("AEOI_ATTR"), eq(Boolean.TRUE));

    List<ConsolidationReglementaireDTO> result =
            spyService.getAllConsolidationReglementaireForThirdParty(in);

    org.junit.Assert.assertSame(list, result);
    org.junit.Assert.assertTrue(aeoi.getContainsSmt());
    org.junit.Assert.assertTrue(aeoi.getContainsEssentialData());
}


@Test
public void testGetAllConsolidationReglementaireForThirdParty_whenGetFieldThrowsException_mappingContinues() throws Exception {
    ServiceFacadeImpl spyService = Mockito.spy(service);

    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(1000);

    ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
    dto.setReference("DTO-EX");
    dto.setAeoiStatus(new StatutReglementaireDTO());
    dto.setFatcaSignaletiquePM(new FatcaSignaletiquePMDTO());
    dto.setFatcaUsStatus(new FatcaStatusTiersDTO());

    List<ConsolidationReglementaireDTO> list = Collections.singletonList(dto);
    when(ctgFacade.getAllConsolidationReglementaireForThirdParty(in)).thenReturn(list);

    SMTOutput smt = mock(SMTOutput.class);
    when(smt.getReferenceAttributSMT()).thenReturn("ANY_ATTR");
    when(smt.getReferenceTechniqueSMT()).thenReturn("DTO-EX");

    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.put(1000, Collections.singletonList(smt));

    // provoque une exception dans le bloc try du mapping SMT
    PowerMockito.doThrow(new RuntimeException("test"))
            .when(spyService, "getField", eq("ANY_ATTR"), eq(Boolean.TRUE));

    // la méthode ne doit PAS lancer d'exception (l'erreur est juste loggée)
    List<ConsolidationReglementaireDTO> result =
            spyService.getAllConsolidationReglementaireForThirdParty(in);

    org.junit.Assert.assertSame(list, result);
    // containsSmt reste FALSE puisqu'on n'a pas pu mapper
    org.junit.Assert.assertFalse(dto.getContainsSmt());
}


