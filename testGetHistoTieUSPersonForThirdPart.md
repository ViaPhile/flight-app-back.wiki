@Test
public void testGetHistoTieUSPersonForThirdParty_withoutSmt_setsScreenFieldsAndState() throws ArtException {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(123);

    CtgResumptionKey<TieUSPersonResumption> key = new CtgResumptionKey<>();

    TieUSPerson us = mock(TieUSPerson.class);
    // valeurs de base
    Boolean isUsPerson = Boolean.TRUE;
    Object startDate = new Object(); // adapte le type si nécessaire
    Object endDate = new Object();

    when(us.getTieIsUSPerson()).thenReturn(isUsPerson);
    when(us.getTieUSPersonStartDate()).thenReturn(startDate);
    when(us.getTieUSPersonEndDate()).thenReturn(endDate);

    List<TieUSPerson> data = Collections.singletonList(us);
    PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page =
            new PageData<>(data, key, false);

    when(ctgFacade.getHistoTieUSPersonForThirdParty(in, key)).thenReturn(page);

    // pcSMTOutput ne contient rien pour ce tiers
    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.clear();

    // when
    PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> result =
            service.getHistoTieUSPersonForThirdParty(in, key);

    // then
    org.junit.Assert.assertSame(page, result);
    org.junit.Assert.assertEquals(Integer.valueOf(100), key.getMaxRecords());

    verify(us).setTieIsUSPersonScreen(isUsPerson);
    verify(us).setTieUSPersonStartDateScreen(startDate);
    verify(us).setTieUSPersonEndDateScreen(endDate);
    verify(us).setState(State.read);

    // aucun mapping SMT, donc containsSmt/containsEssentialData jamais touchés
    verify(us, never()).setContainsSmt(Boolean.TRUE);
    verify(us, never()).setContainsEssentialData(anyBoolean());
}


@Test
public void testGetHistoTieUSPersonForThirdParty_withSmtButNoRefTechMatch_noMapping() throws ArtException {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(456);

    CtgResumptionKey<TieUSPersonResumption> key = new CtgResumptionKey<>();

    TieUSPerson us = mock(TieUSPerson.class);
    when(us.getTieIsUSPerson()).thenReturn(Boolean.FALSE);
    when(us.getTieUSPersonStartDate()).thenReturn("start");
    when(us.getTieUSPersonEndDate()).thenReturn("end");
    when(us.getReferenceUSPerson()).thenReturn("REF-US");

    List<TieUSPerson> data = Collections.singletonList(us);
    PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page =
            new PageData<>(data, key, false);

    when(ctgFacade.getHistoTieUSPersonForThirdParty(in, key)).thenReturn(page);

    // SMT présents, mais refTech != referenceUSPerson
    SMTOutput smt = mock(SMTOutput.class);
    when(smt.getReferenceAttributSMT()).thenReturn("ANY_ATTR");
    when(smt.getReferenceTechniqueSMT()).thenReturn("OTHER-REF");

    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.clear();
    pcSmt.put(456, Collections.singletonList(smt));

    // when
    PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> result =
            service.getHistoTieUSPersonForThirdParty(in, key);

    // then
    org.junit.Assert.assertSame(page, result);
    verify(us).setTieIsUSPersonScreen(Boolean.FALSE);
    verify(us).setState(State.read);

    // pas de mapping, donc containsSmt/containsEssentialData jamais positifs
    verify(us, never()).setContainsSmt(Boolean.TRUE);
    verify(us, never()).setContainsEssentialData(true);
}


@Test
public void testGetHistoTieUSPersonForThirdParty_withMatchingSmt_setsContainsFlags() throws Exception {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(789);

    CtgResumptionKey<TieUSPersonResumption> key = new CtgResumptionKey<>();

    // VRAIE instance pour que getClass() soit la bonne
    TieUSPerson us = new TieUSPerson();
    us.setTieIsUSPerson(Boolean.TRUE);
    us.setTieUSPersonStartDate(null); // mets ce que tu veux
    us.setTieUSPersonEndDate(null);
    us.setReferenceUSPerson("REF-US");
    us.setContainsSmt(Boolean.FALSE);

    List<TieUSPerson> data = Collections.singletonList(us);
    PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page =
            new PageData<>(data, key, false);

    when(ctgFacade.getHistoTieUSPersonForThirdParty(in, key)).thenReturn(page);

    // SMT qui matche referenceUSPerson
    SMTOutput smt = mock(SMTOutput.class);
    // ⚠️ ADAPTE "SMT_ATTR_US" à une vraie valeur @MappingSmt de TieUSPerson
    when(smt.getReferenceAttributSMT()).thenReturn("SMT_ATTR_US");
    when(smt.getReferenceTechniqueSMT()).thenReturn("REF-US");
    when(smt.getLibelleAncienneValeurSMT()).thenReturn("OLD_VAL");
    // code != VALI -> doit provoquer containSmt = true
    when(smt.getCodeEtatSMT()).thenReturn("ENCOURS");
    when(smt.getUtilisateurSer()).thenReturn("EMP001");

    @SuppressWarnings("unchecked")
    Map<Integer, List<SMTOutput>> pcSmt =
            (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
    pcSmt.clear();
    pcSmt.put(789, Collections.singletonList(smt));

    // liste des employés SER contenant EMP001
    List<String> employe = new ArrayList<>();
    employe.add("EMP001");
    setStaticField(ServiceFacadeImpl.class, "employeSER", employe);

    // when
    PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> result =
            service.getHistoTieUSPersonForThirdParty(in, key);

    // then
    org.junit.Assert.assertSame(page, result);

    // Le mapping SMT devrait avoir mis containsSmt à true
    org.junit.Assert.assertTrue(us.getContainsSmt());
    // Et comme EMP001 est SER, containsEssentialData devrait aussi être true
    org.junit.Assert.assertTrue(us.getContainsEssentialData());
}


@Test
public void testGetHistoTieUSPersonForThirdParty_whenCtgProgramExecutionException_wrappedInArtException() throws Exception {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(999);

    CtgResumptionKey<TieUSPersonResumption> key = new CtgResumptionKey<>();

    CtgProgramExecutionException cex =
            new CtgProgramExecutionException("ERR_CODE", "MSG_CODE");

    when(ctgFacade.getHistoTieUSPersonForThirdParty(in, key)).thenThrow(cex);

    try {
        service.getHistoTieUSPersonForThirdParty(in, key);
        org.junit.Assert.fail("ArtException expected");
    } catch (ArtException e) {
        org.junit.Assert.assertEquals("ERR_CODE", e.getErrorCode());
        org.junit.Assert.assertEquals("MSG_CODE", e.getMessageCode());
    }
}


@Test
public void testGetHistoTieUSPersonForThirdParty_whenUnexpectedException_wrappedWithGenericArtException() throws Exception {
    TieInput in = mock(TieInput.class);
    when(in.getIdTiers()).thenReturn(42);

    CtgResumptionKey<TieUSPersonResumption> key = new CtgResumptionKey<>();

    when(ctgFacade.getHistoTieUSPersonForThirdParty(in, key))
            .thenThrow(new RuntimeException("boom"));

    try {
        service.getHistoTieUSPersonForThirdParty(in, key);
        org.junit.Assert.fail("ArtException expected");
    } catch (ArtException e) {
        org.junit.Assert.assertEquals("-1", e.getErrorCode());
        org.junit.Assert.assertTrue(e.getMessage().contains("Une erreur est survenue lors de la récupération de l'historique de domicile US ID = "));
        // on peut aussi vérifier qu'il contient l'id tiers:
        org.junit.Assert.assertTrue(e.getMessage().contains("42"));
    }
}
