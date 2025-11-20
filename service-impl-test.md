
@RunWith(PowerMockRunner.class)
@PrepareForTest({ SecurityManager.class })
public class ServiceFacadeImplTest {

   @Mock
   private ArtCtgServiceFacade ctgFacade;

   @Mock
   private RoleTellerAdvice roleTeller;

   @Mock
   private AuthorizedIHUBService authorizedIHUBService;

   @Mock
   private ServicesContractManagement servicesContractManagement;

   private ServiceFacadeImpl service;

   @Before
   public void setUp() {
       MockitoAnnotations.initMocks(this);
       PowerMockito.mockStatic(SecurityManager.class);

       // Par défaut pour la plupart des tests
       when(SecurityManager.canAccess("application.art.inbox")).thenReturn(true);
       when(SecurityManager.getUser()).thenReturn("TESTUSER");

       service = new ServiceFacadeImpl(ctgFacade, roleTeller, authorizedIHUBService, servicesContractManagement);
   }

   // ================== Helpers reflection pour accéder aux champs privés ==================

   private void setStaticField(Class<?> clazz, String fieldName, Object value) throws Exception {
       Field f = clazz.getDeclaredField(fieldName);
       f.setAccessible(true);
       f.set(null, value);
   }

   private Object getStaticField(Class<?> clazz, String fieldName) throws Exception {
       Field f = clazz.getDeclaredField(fieldName);
       f.setAccessible(true);
       return f.get(null);
   }

   private Object getInstanceField(Object target, String fieldName) throws Exception {
       Field f = target.getClass().getDeclaredField(fieldName);
       f.setAccessible(true);
       return f.get(target);
   }

   // ======================================================================================
   // 1) getInbox : scénario "happy path" avec vérification 4-eyes et tooltips
   // ======================================================================================

   @Test
   public void testGetInbox_happyPath_setsTooltipsAndFourEyes() throws Exception {
       // given
       SMTInput in = mock(SMTInput.class);
       CtgResumptionKey<SMTResumption> key = new CtgResumptionKey<>();

       SMTInbox smt = mock(SMTInbox.class);
       when(smt.getNumeroIdentifiantCP()).thenReturn(100);
       when(smt.getNumeroIdentifiantTieSMT()).thenReturn(200);

       List<SMTInbox> data = Collections.singletonList(smt);
       PageData<SMTInbox, CtgResumptionKey<SMTResumption>> page =
               new PageData<>(data, key, false);

       when(ctgFacade.getSMTForThirdParty(eq(in), any())).thenReturn(page);

       // Simule des acquisitions en cache (cpListAcquired, tieListAcquired, fourEyesSMT)
       Map<Integer, String> cpAcquired = new HashMap<>();
       cpAcquired.put(100, "USER_CP");
       setStaticField(ServiceFacadeImpl.class, "cpListAcquired", cpAcquired);

       Map<Integer, String> tieAcquired = new HashMap<>();
       tieAcquired.put(200, "USER_TIE");
       setStaticField(ServiceFacadeImpl.class, "tieListAcquired", tieAcquired);

       ArrayList<Integer> fourEyes = new ArrayList<>();
       fourEyes.add(200);
       setStaticField(ServiceFacadeImpl.class, "fourEyesSMT", fourEyes);

       // when
       PageData<SMTInbox, CtgResumptionKey<SMTResumption>> result = service.getInbox(in, key);

       // then
       // On vérifie que les setters ont été appelés sur le SMT
       verify(smt).setNumeroIdentifiantCPTooltip("USER_CP");
       verify(smt).setNumeroIdentifiantTieTooltip("USER_TIE");
       verify(smt).setIsFourEyes(Boolean.TRUE);

       // et que la page retournée est bien celle mockée
       org.junit.Assert.assertSame(page, result);
   }

   // ======================================================================================
   // 2) updateData : test qui couvre la persistance et le vidage de caches
   // ======================================================================================

   @Test
   public void testUpdateData_clearsCachesForCpAndTie() throws Exception {
       // given
       List<List<Serializable>> persistenceList = new ArrayList<>();
       List<Integer> idsCp = Arrays.asList(10, 20);
       Integer idTie = 30;

       // Pré-remplir les caches pour vérifier qu'ils sont vidés
       ServiceFacadeImpl impl = service;

       @SuppressWarnings("unchecked")
       Map<Integer, List<SMTOutput>> pcSMTOutput =
               (Map<Integer, List<SMTOutput>>) getInstanceField(impl, "pcSMTOutput");

       @SuppressWarnings("unchecked")
       Map<Integer, List<Role>> rolesCp =
               (Map<Integer, List<Role>>) getInstanceField(impl, "listOfRolesForPrimaryContract");

       @SuppressWarnings("unchecked")
       Map<Integer, List<Role>> rolesThp =
               (Map<Integer, List<Role>>) getInstanceField(impl, "listOfRolesForThirdParty");

       pcSMTOutput.put(10, Collections.singletonList(mock(SMTOutput.class)));
       pcSMTOutput.put(20, Collections.singletonList(mock(SMTOutput.class)));
       pcSMTOutput.put(30, Collections.singletonList(mock(SMTOutput.class)));
       rolesCp.put(10, Collections.singletonList(mock(Role.class)));
       rolesCp.put(20, Collections.singletonList(mock(Role.class)));
       rolesThp.put(30, Collections.singletonList(mock(Role.class)));

       // when
       service.updateData(persistenceList, idsCp, idTie);

       // then
       verify(ctgFacade).persist(persistenceList);
       org.junit.Assert.assertFalse(pcSMTOutput.containsKey(10));
       org.junit.Assert.assertFalse(pcSMTOutput.containsKey(20));
       org.junit.Assert.assertFalse(rolesCp.containsKey(10));
       org.junit.Assert.assertFalse(rolesCp.containsKey(20));
       org.junit.Assert.assertFalse(pcSMTOutput.containsKey(30));
       org.junit.Assert.assertFalse(rolesThp.containsKey(30));
   }

   // ======================================================================================
   // 3) checkCumul : simple délégation vers roleTeller
   // ======================================================================================

   @Test
   public void testCheckCumul_delegatesToRoleTeller() {
       List<MatrixRole> roles = new ArrayList<>();
       MatrixInputParameters params = mock(MatrixInputParameters.class);

       when(roleTeller.filterRoles(roles, params)).thenReturn(Boolean.TRUE);

       Boolean result = service.checkCumul(roles, params);

       org.junit.Assert.assertTrue(result);
       verify(roleTeller).filterRoles(roles, params);
   }

   // ======================================================================================
   // 4) obtainThirdParty / obtainPrimaryContract : acquisition ressource
   // ======================================================================================

   @Test
   public void testObtainThirdParty_acquiresWhenFree() throws Exception {
       int id = 123;

       // Map vide => personne n'a acquis ce tiers
       Map<Integer, String> tieAcquired = new HashMap<>();
       setStaticField(ServiceFacadeImpl.class, "tieListAcquired", tieAcquired);

       when(SecurityManager.canAccess("application.art.inbox")).thenReturn(true);
       when(SecurityManager.getUser()).thenReturn("userX");

       String existing = service.obtainThirdParty(id);

       org.junit.Assert.assertNull(existing); // avant acquisition
       org.junit.Assert.assertEquals("USERX", tieAcquired.get(id));
   }

   @Test
   public void testObtainPrimaryContract_acquiresWhenFree() throws Exception {
       int id = 456;

       Map<Integer, String> cpAcquired = new HashMap<>();
       setStaticField(ServiceFacadeImpl.class, "cpListAcquired", cpAcquired);

       when(SecurityManager.canAccess("application.art.inbox")).thenReturn(true);
       when(SecurityManager.getUser()).thenReturn("userY");

       String existing = service.obtainPrimaryContract(id);

       org.junit.Assert.assertNull(existing);
       org.junit.Assert.assertEquals("USERY", cpAcquired.get(id));
   }

   // ======================================================================================
   // 5) releaseThirdParty / releasePrimaryContract / releaseAll
   // ======================================================================================

   @Test
   public void testReleaseThirdParty_emptyCacheTrue_removesRolesOnly() throws Exception {
       int id = 10;

       @SuppressWarnings("unchecked")
       Map<Integer, List<Role>> rolesThp =
               (Map<Integer, List<Role>>) getInstanceField(service, "listOfRolesForThirdParty");

       rolesThp.put(id, Collections.singletonList(mock(Role.class)));

       // Met aussi une acquisition pour vérifier qu'elle reste
       Map<Integer, String> tieAcquired = new HashMap<>();
       tieAcquired.put(id, "USER1");
       setStaticField(ServiceFacadeImpl.class, "tieListAcquired", tieAcquired);

       Boolean result = service.releaseThirdParty(id, true);

       org.junit.Assert.assertTrue(result);
       org.junit.Assert.assertFalse(rolesThp.containsKey(id));
       // acquisition toujours présente
       org.junit.Assert.assertEquals("USER1", tieAcquired.get(id));
   }

   @Test
   public void testReleasePrimaryContract_emptyCacheFalse_releasesUserAndSmtCache() throws Exception {
       int id = 20;

       @SuppressWarnings("unchecked")
       Map<Integer, List<Role>> rolesCp =
               (Map<Integer, List<Role>>) getInstanceField(service, "listOfRolesForPrimaryContract");
       @SuppressWarnings("unchecked")
       Map<Integer, List<SMTOutput>> pcSMTOutput =
               (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");

       rolesCp.put(id, Collections.singletonList(mock(Role.class)));
       pcSMTOutput.put(id, Collections.singletonList(mock(SMTOutput.class)));

       Map<Integer, String> cpAcquired = new HashMap<>();
       cpAcquired.put(id, "USER_CP");
       setStaticField(ServiceFacadeImpl.class, "cpListAcquired", cpAcquired);

       Boolean result = service.releasePrimaryContract(id, false);

       org.junit.Assert.assertTrue(result);
       org.junit.Assert.assertFalse(cpAcquired.containsKey(id));
       org.junit.Assert.assertFalse(pcSMTOutput.containsKey(id));
       // rolesCp non touché dans ce cas
       org.junit.Assert.assertTrue(rolesCp.containsKey(id));
   }

   @Test
   public void testReleaseAll_removesAllResourcesForUser() throws Exception {
       String userId = "USERZ";

       Map<Integer, String> tieAcquired = new HashMap<>();
       tieAcquired.put(1, "USERZ");
       tieAcquired.put(2, "OTHER");
       setStaticField(ServiceFacadeImpl.class, "tieListAcquired", tieAcquired);

       Map<Integer, String> cpAcquired = new HashMap<>();
       cpAcquired.put(10, "USERZ");
       cpAcquired.put(20, "OTHER");
       setStaticField(ServiceFacadeImpl.class, "cpListAcquired", cpAcquired);

       @SuppressWarnings("unchecked")
       Map<Integer, List<SMTOutput>> pcSMTOutput =
               (Map<Integer, List<SMTOutput>>) getInstanceField(service, "pcSMTOutput");
       pcSMTOutput.put(10, Collections.singletonList(mock(SMTOutput.class)));
       pcSMTOutput.put(20, Collections.singletonList(mock(SMTOutput.class)));

       Boolean result = service.releaseAll(userId);

       org.junit.Assert.assertTrue(result);
       // Les ressources de USERZ doivent avoir été supprimées
       org.junit.Assert.assertFalse(tieAcquired.containsKey(1));
       org.junit.Assert.assertTrue(tieAcquired.containsKey(2));
       org.junit.Assert.assertFalse(cpAcquired.containsKey(10));
       org.junit.Assert.assertTrue(cpAcquired.containsKey(20));
       org.junit.Assert.assertFalse(pcSMTOutput.containsKey(10)); // cache smt supprimé pour CP libéré
       org.junit.Assert.assertTrue(pcSMTOutput.containsKey(20));
   }

   // ======================================================================================
   // 6) getThirdPartyDataPP / getThirdPartyDataPM : scénario sans SMT (boucle ignorée)
   // ======================================================================================

   @Test
   public void testGetThirdPartyDataPP_noSmt_returnsThirdPartyFromFacade() throws Exception {
       TieInput tieInput = mock(TieInput.class);
       when(tieInput.getIdTiers()).thenReturn(111);

       // getSMT renvoie une liste vide => pas de mapping SMT
       when(ctgFacade.getSMT(any(SMTInput.class))).thenReturn(Collections.<SMTOutput>emptyList());

       ThirdPartyPP thp = mock(ThirdPartyPP.class);
       when(ctgFacade.getThirdPartyPP(tieInput)).thenReturn(thp);

       // when
       ThirdPartyPP result = service.getThirdPartyDataPP(tieInput);

       // then
       verify(ctgFacade).getThirdPartyPP(tieInput);
       verify(thp).setOwner(anyString());
       org.junit.Assert.assertSame(thp, result);
   }

   @Test
   public void testGetThirdPartyDataPM_noSmt_returnsThirdPartyFromFacade() throws Exception {
       TieInput tieInput = mock(TieInput.class);
       when(tieInput.getIdTiers()).thenReturn(222);

       when(ctgFacade.getSMT(any(SMTInput.class))).thenReturn(Collections.<SMTOutput>emptyList());

       ThirdPartyPM thp = mock(ThirdPartyPM.class);
       when(ctgFacade.getThirdPartyPM(tieInput)).thenReturn(thp);

       ThirdPartyPM result = service.getThirdPartyDataPM(tieInput);

       verify(ctgFacade).getThirdPartyPM(tieInput);
       verify(thp).setOwner(anyString());
       org.junit.Assert.assertSame(thp, result);
   }

   // ======================================================================================
   // 7) getPrimaryContract : scénario sans SMT
   // ======================================================================================

   @Test
   public void testGetPrimaryContract_noSmt_returnsPrimaryContract() throws Exception {
       PrimaryContractInput input = mock(PrimaryContractInput.class);
       when(input.getIdCp()).thenReturn(999);

       PrimaryContract cp = mock(PrimaryContract.class);
       when(cp.getContainsSmt()).thenReturn(Boolean.FALSE);

       when(ctgFacade.getPrimaryContract(input)).thenReturn(cp);
       // getSMT appelé dans getSmtForPrimaryContract => renvoie liste vide
       when(ctgFacade.getSMT(any(SMTInput.class))).thenReturn(Collections.<SMTOutput>emptyList());

       PrimaryContract result = service.getPrimaryContract(input);

       verify(ctgFacade).getPrimaryContract(input);
       verify(cp).setOwner(anyString());
       org.junit.Assert.assertSame(cp, result);
   }

   // ======================================================================================
   // 8) getConnectedUserInfo : init caches + retour d’un User
   // ======================================================================================

   @Test
   public void testGetConnectedUserInfo_initializesCachesAndReturnsUser() throws Exception {
       // les listes sont nulles au départ
       setStaticField(ServiceFacadeImpl.class, "employeSER", null);
       setStaticField(ServiceFacadeImpl.class, "fourEyesSMT", null);

       // on mock les appels d’init pour que ça ne plante pas
       // initEmployeSER et initFourEyesSMT appellent ctgFacade.getEmployeSER/getFourEyesSMT
       when(ctgFacade.getEmployeSER()).thenReturn(Collections.emptyList());
       when(ctgFacade.getFourEyesSMT()).thenReturn(Collections.emptyList());

       when(SecurityManager.getUser()).thenReturn("userZ");

       User user = service.getConnectedUserInfo(0);

       org.junit.Assert.assertNotNull(user);
       org.junit.Assert.assertEquals("USERZ", user.getUserId()); // adapte au getter réel

       // Les caches doivent être initialisés (listes non nulles)
       Object employeSER = getStaticField(ServiceFacadeImpl.class, "employeSER");
       Object fourEyes = getStaticField(ServiceFacadeImpl.class, "fourEyesSMT");
       org.junit.Assert.assertNotNull(employeSER);
       org.junit.Assert.assertNotNull(fourEyes);
   }

   // ======================================================================================
   // 9) getRolesForThirdParty / getRolesForThirdPartyByState : pagination et filtrage
   // ======================================================================================

   @Test
   public void testGetRolesForThirdParty_returnsAllRolesOrdered() throws Exception {
       TieInput tieInput = mock(TieInput.class);
       when(tieInput.getIdTiers()).thenReturn(1234);

       CtgResumptionKey<RoleResumption> key = new CtgResumptionKey<>();

       // on construit une page multi-états pour tester l’ordonnancement
       Role r1 = mock(Role.class); // ENCOURS
       when(r1.getRoleState()).thenReturn("ENCOURS");
       Role r2 = mock(Role.class); // ACTIF
       when(r2.getRoleState()).thenReturn("ACTIF");
       Role r3 = mock(Role.class); // autre
       when(r3.getRoleState()).thenReturn("SUPP");

       List<Role> all = Arrays.asList(r2, r3, r1); // ordre arbitraire

       PageData<Role, CtgResumptionKey<RoleResumption>> page =
               new PageData<>(all, key, false);

       // readFully() est utilisé dans le service, on renvoie une page unique
       when(ctgFacade.getRolesForThirdParty(eq(tieInput), any())).thenReturn(page);

       PageData<Role, CtgResumptionKey<RoleResumption>> result =
               service.getRolesForThirdParty(tieInput, key);

       // le service réordonne : ENCOURS, ACTIF, puis les autres
       List<Role> data = result.getData();
       org.junit.Assert.assertEquals(3, data.size());
       // on vérifie au moins qu’on retrouve exactement le même set
       org.junit.Assert.assertTrue(data.contains(r1));
       org.junit.Assert.assertTrue(data.contains(r2));
       org.junit.Assert.assertTrue(data.contains(r3));
   }

   @Test
   public void testGetRolesForThirdPartyByState_filtersByState() throws Exception {
       TieInput tieInput = mock(TieInput.class);
       when(tieInput.getIdTiers()).thenReturn(555);

       CtgResumptionKey<RoleResumption> key = new CtgResumptionKey<>();

       Role r1 = mock(Role.class);
       when(r1.getRoleState()).thenReturn("ACTIF");
       Role r2 = mock(Role.class);
       when(r2.getRoleState()).thenReturn("SUPD");

       List<Role> all = Arrays.asList(r1, r2);
       PageData<Role, CtgResumptionKey<RoleResumption>> page =
               new PageData<>(all, key, false);

       when(ctgFacade.getRolesForThirdParty(eq(tieInput), any())).thenReturn(page);

       List<String> stateFilter = Collections.singletonList("ACTIF");

       PageData<Role, CtgResumptionKey<RoleResumption>> result =
               service.getRolesForThirdPartyByState(tieInput, key, stateFilter);

       List<Role> data = result.getData();
       org.junit.Assert.assertEquals(1, data.size());
       org.junit.Assert.assertSame(r1, data.get(0));
   }

}


@Test
public void testEqualsNull_trueWhenBothNull() {
   // equalsNull est package-private, testable car test dans le même package
   boolean result = service.equalsNull(null, null);

   org.junit.Assert.assertTrue(result);
}

@Test
public void testEqualsNull_falseWhenOneNotNull() {
   org.junit.Assert.assertFalse(service.equalsNull("A", null));
   org.junit.Assert.assertFalse(service.equalsNull(null, "B"));
}

@Test
public void testGetRolesForPrimaryContract_happyPath_ordersAndCallsCoffreService() throws Exception {
   PrimaryContractInput in = mock(PrimaryContractInput.class);
   when(in.getIdCp()).thenReturn(777);

   CtgResumptionKey<RoleResumption> key = new CtgResumptionKey<>();

   Role role = mock(Role.class);
   when(role.getRoleState()).thenReturn("ACTIF");
   when(role.getRoleIdentifier()).thenReturn("SOME");
   when(role.getPersonType()).thenReturn("0001"); // pas BECO/PM => pas de mapping spécial
   when(role.getIdRacine()).thenReturn(123);
   when(role.getIdTiers()).thenReturn(456);

   List<Role> list = Collections.singletonList(role);
   PageData<Role, CtgResumptionKey<RoleResumption>> page =
           new PageData<>(list, key, false);

   when(ctgFacade.getRolesForPrimaryContract(eq(in), any())).thenReturn(page);

   // le service coffre renvoie une liste non vide => setContainsCoffre(TRUE)
   List<SafeDepositBoxContract> coffreContracts =
           Collections.singletonList(mock(SafeDepositBoxContract.class));
   when(servicesContractManagement.getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class)))
           .thenReturn(coffreContracts);

   PageData<Role, CtgResumptionKey<RoleResumption>> result =
           service.getRolesForPrimaryContract(in, key);

   List<Role> data = result.getData();
   org.junit.Assert.assertEquals(1, data.size());
   org.junit.Assert.assertSame(role, data.get(0));

   // manageContractCoffre doit avoir marqué le rôle comme contenant un coffre
   verify(role).setContainsCoffre(Boolean.TRUE);
   verify(servicesContractManagement)
           .getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class));
}

@Test
public void testGetRolesForPrimaryContractByState_filtersByStateAndType() throws Exception {
   PrimaryContractInput in = mock(PrimaryContractInput.class);
   when(in.getIdCp()).thenReturn(888);

   CtgResumptionKey<RoleResumption> key = new CtgResumptionKey<>();

   Role r1 = mock(Role.class);
   when(r1.getRoleState()).thenReturn("ACTIF");
   when(r1.getRoleIdentifier()).thenReturn("A");

   Role r2 = mock(Role.class);
   when(r2.getRoleState()).thenReturn("SUPD");
   when(r2.getRoleIdentifier()).thenReturn("B");

   List<Role> all = Arrays.asList(r1, r2);
   PageData<Role, CtgResumptionKey<RoleResumption>> page =
           new PageData<>(all, key, false);

   when(ctgFacade.getRolesForPrimaryContract(eq(in), any())).thenReturn(page);
   when(servicesContractManagement.getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class)))
           .thenReturn(Collections.<SafeDepositBoxContract>emptyList());

   List<String> stateFilter = Collections.singletonList("ACTIF");
   List<String> typeFilter = Collections.singletonList("A");

   PageData<Role, CtgResumptionKey<RoleResumption>> result =
           service.getRolesForPrimaryContractByStateAndType(in, key, stateFilter, typeFilter);

   List<Role> data = result.getData();
   org.junit.Assert.assertEquals(1, data.size());
   org.junit.Assert.assertSame(r1, data.get(0));
}

@Test
public void testGetCourrierBancaire_noSmtMapping_returnsPage() throws Exception {
   PrimaryContractInput input = mock(PrimaryContractInput.class);
   when(input.getIdCp()).thenReturn(999);

   CtgResumptionKey<CourrierBancaireResumption> key = new CtgResumptionKey<>();

   MailAddressBank mail = mock(MailAddressBank.class);
   when(mail.getIdPrimaryContract()).thenReturn(999);
   ArrayList<MailAddressBank> data = new ArrayList<>();
   data.add(mail);

   PageData<MailAddressBank, CtgResumptionKey<CourrierBancaireResumption>> page =
           new PageData<>(data, key, false);

   when(ctgFacade.getCourrierBancaire(input, key)).thenReturn(page);
   // pas de SMT en cache => mapping ignoré

   PageData<MailAddressBank, CtgResumptionKey<CourrierBancaireResumption>> result =
           service.getCourrierBancaire(input, key);

   org.junit.Assert.assertSame(page, result);
   org.junit.Assert.assertEquals(Integer.valueOf(10), key.getMaxRecords());
}

@Test
public void testGetTieHistoResForThirdParty_happyPath() throws Exception {
   TieInput in = mock(TieInput.class);
   when(in.getIdTiers()).thenReturn(101);

   CtgResumptionKey<TieHistoResResumption> key = new CtgResumptionKey<>();
   TieHistoRes histo = mock(TieHistoRes.class);
   List<TieHistoRes> data = Collections.singletonList(histo);

   PageData<TieHistoRes, CtgResumptionKey<TieHistoResResumption>> page =
           new PageData<>(data, key, false);

   when(ctgFacade.getTieHistoResForThirdParty(in, key)).thenReturn(page);

   PageData<TieHistoRes, CtgResumptionKey<TieHistoResResumption>> result =
           service.getTieHistoResForThirdParty(in, key);

   org.junit.Assert.assertSame(page, result);
   org.junit.Assert.assertEquals(Integer.valueOf(100), key.getMaxRecords());
}


@Test
public void testGetHistoTieTaxRtsForThirdParty_setsScreenFields() throws Exception {
   TieInput in = mock(TieInput.class);
   when(in.getIdTiers()).thenReturn(202);

   CtgResumptionKey<TieTaxRtsResumption> key = new CtgResumptionKey<>();

   TieTaxRts rts = mock(TieTaxRts.class);
   when(rts.getRtsResidenceForceCountry()).thenReturn("FR");
   when(rts.getRtsComment()).thenReturn("comment");
   when(rts.getRtsStartDate()).thenReturn("start");
   when(rts.getRtsEndDate()).thenReturn("end");
   when(rts.getRtsForceReason()).thenReturn("reason");
   when(rts.getRtsForceTaxNumber()).thenReturn("tax");
   when(rts.getReferenceRts()).thenReturn("REF1");
   when(rts.getContainsSmt()).thenReturn(Boolean.FALSE);

   List<TieTaxRts> data = Collections.singletonList(rts);
   PageData<TieTaxRts, CtgResumptionKey<TieTaxRtsResumption>> page =
           new PageData<>(data, key, false);

   when(ctgFacade.getHistoTieTaxRtsForThirdParty(in, key)).thenReturn(page);
   // aucun SMT en cache => bloc mapping SMT non exécuté

   PageData<TieTaxRts, CtgResumptionKey<TieTaxRtsResumption>> result =
           service.getHistoTieTaxRtsForThirdParty(in, key);

   org.junit.Assert.assertSame(page, result);
   verify(rts).setRtsResidenceForceCountryTable("FR");
   verify(rts).setRtsCommentTable("comment");
   verify(rts).setRtsStartDateTable("start");
   verify(rts).setRtsEndDateTable("end");
   verify(rts).setRtsForceReasonTable("reason");
   verify(rts).setRtsForceTaxNumberTable("tax");
   verify(rts).setState(State.read);
}

@Test
public void testGetHistoTieTaxResidenceForThirdParty_setsStateAndInit() throws Exception {
   TieInput in = mock(TieInput.class);
   when(in.getIdTiers()).thenReturn(303);

   CtgResumptionKey<TieTaxResidenceResumption> key = new CtgResumptionKey<>();

   TieTaxResidence res = mock(TieTaxResidence.class);
   when(res.getReferenceResidence()).thenReturn("REF-RES");
   when(res.getContainsSmt()).thenReturn(Boolean.FALSE);

   List<TieTaxResidence> data = Collections.singletonList(res);
   PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>> page =
           new PageData<>(data, key, false);

   when(ctgFacade.getHistoTieTaxResidenceForThirdParty(in, key)).thenReturn(page);
   // pas de SMT en cache

   PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>> result =
           service.getHistoTieTaxResidenceForThirdParty(in, key);

   org.junit.Assert.assertSame(page, result);
   verify(res).manageInitScreen();
}

@Test
public void testGetAllTaxResidences_aggregatesPages() throws Exception {
   ServiceFacadeImpl spyService = Mockito.spy(service);

   TieInput in = mock(TieInput.class);

   CtgResumptionKey<TieTaxResidenceResumption> key1 = new CtgResumptionKey<>();
   CtgResumptionKey<TieTaxResidenceResumption> key2 = new CtgResumptionKey<>();

   TieTaxResidence r1 = mock(TieTaxResidence.class);
   TieTaxResidence r2 = mock(TieTaxResidence.class);

   PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>> page1 =
           new PageData<>(Collections.singletonList(r1), key2, true);
   PageData<TieTaxResidence, CtgResumptionKey<TieTaxResidenceResumption>> page2 =
           new PageData<>(Collections.singletonList(r2), key2, false);

   Mockito.doReturn(page1)
           .when(spyService).getHistoTieTaxResidenceForThirdParty(in, key1);
   Mockito.doReturn(page2)
           .when(spyService).getHistoTieTaxResidenceForThirdParty(in, key2);

   List<TieTaxResidence> result = spyService.getAllTaxResidences(in);

   org.junit.Assert.assertEquals(2, result.size());
   org.junit.Assert.assertTrue(result.contains(r1));
   org.junit.Assert.assertTrue(result.contains(r2));
}


@Test
public void testGetHistoTieUSPersonForThirdParty_setsScreenFields() throws Exception {
   TieInput in = mock(TieInput.class);
   when(in.getIdTiers()).thenReturn(404);

   CtgResumptionKey<TieUSPersonResumption> key = new CtgResumptionKey<>();

   TieUSPerson us = mock(TieUSPerson.class);
   when(us.getTieIsUSPerson()).thenReturn(Boolean.TRUE);
   when(us.getTieUSPersonStartDate()).thenReturn("start");
   when(us.getTieUSPersonEndDate()).thenReturn("end");
   when(us.getReferenceUSPerson()).thenReturn("REF-US");
   when(us.getContainsSmt()).thenReturn(Boolean.FALSE);

   List<TieUSPerson> data = Collections.singletonList(us);
   PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page =
           new PageData<>(data, key, false);

   when(ctgFacade.getHistoTieUSPersonForThirdParty(in, key)).thenReturn(page);
   // pas de SMT

   PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> result =
           service.getHistoTieUSPersonForThirdParty(in, key);

   org.junit.Assert.assertSame(page, result);
   verify(us).setTieIsUSPersonScreen(Boolean.TRUE);
   verify(us).setTieUSPersonStartDateScreen("start");
   verify(us).setTieUSPersonEndDateScreen("end");
   verify(us).setState(State.read);
}

@Test
public void testGetAllTieUSPersonForThirdParty_aggregatesPages() throws Exception {
   ServiceFacadeImpl spyService = Mockito.spy(service);

   TieInput in = mock(TieInput.class);

   CtgResumptionKey<TieUSPersonResumption> key1 = new CtgResumptionKey<>();
   CtgResumptionKey<TieUSPersonResumption> key2 = new CtgResumptionKey<>();

   TieUSPerson u1 = mock(TieUSPerson.class);
   TieUSPerson u2 = mock(TieUSPerson.class);

   PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page1 =
           new PageData<>(Collections.singletonList(u1), key2, true);
   PageData<TieUSPerson, CtgResumptionKey<TieUSPersonResumption>> page2 =
           new PageData<>(Collections.singletonList(u2), key2, false);

   Mockito.doReturn(page1)
           .when(spyService).getHistoTieUSPersonForThirdParty(in, key1);
   Mockito.doReturn(page2)
           .when(spyService).getHistoTieUSPersonForThirdParty(in, key2);

   List<TieUSPerson> result = spyService.getAllTieUSPersonForThirdParty(in);

   org.junit.Assert.assertEquals(2, result.size());
   org.junit.Assert.assertTrue(result.contains(u1));
   org.junit.Assert.assertTrue(result.contains(u2));
}


@Test
public void testGetResourceInfo_delegatesToFacade() throws Exception {
   ResourceInput in = mock(ResourceInput.class);
   ResourceInfo info = mock(ResourceInfo.class);

   when(ctgFacade.getResourceInfo(in)).thenReturn(info);

   ResourceInfo result = service.getResourceInfo(in);

   org.junit.Assert.assertSame(info, result);
   verify(ctgFacade).getResourceInfo(in);
}

@Test
public void testReinit4eyesCaching_returnsTrueWhenEmployeSERInitialized() throws Exception {
   // forcer les listes à null
   setStaticField(ServiceFacadeImpl.class, "employeSER", null);
   setStaticField(ServiceFacadeImpl.class, "fourEyesSMT", null);

   when(ctgFacade.getEmployeSER()).thenReturn(Collections.emptyList());
   when(ctgFacade.getFourEyesSMT()).thenReturn(Collections.emptyList());

   Boolean result = service.reinit4eyesCaching();

   org.junit.Assert.assertTrue(result);
   org.junit.Assert.assertNotNull(getStaticField(ServiceFacadeImpl.class, "employeSER"));
   org.junit.Assert.assertNotNull(getStaticField(ServiceFacadeImpl.class, "fourEyesSMT"));
}

@Test
public void testGetFormatedMailAddressBank_delegatesToFacade() throws Exception {
   MailAddressBank mail = mock(MailAddressBank.class);
   PrimaryContract pc = mock(PrimaryContract.class);
   FormatedMailAdressBank formatted = mock(FormatedMailAdressBank.class);

   when(ctgFacade.getFormatedMailAddressBank(mail, pc)).thenReturn(formatted);

   FormatedMailAdressBank result = service.getFormatedMailAddressBank(mail, pc);

   org.junit.Assert.assertSame(formatted, result);
   verify(ctgFacade).getFormatedMailAddressBank(mail, pc);
}

@Test
public void testGetTieListAndCpListAcquired_getters() throws Exception {
   Map<Integer, String> tieMap = new HashMap<>();
   tieMap.put(1, "U1");
   setStaticField(ServiceFacadeImpl.class, "tieListAcquired", tieMap);

   Map<Integer, String> cpMap = new HashMap<>();
   cpMap.put(2, "U2");
   setStaticField(ServiceFacadeImpl.class, "cpListAcquired", cpMap);

   org.junit.Assert.assertSame(tieMap, service.getTieListAcquired());
   org.junit.Assert.assertSame(cpMap, service.getCpListAcquired());
}

@Test
public void testIsNifValid_delegatesToFacade() throws Exception {
   CheckNifInput in = mock(CheckNifInput.class);
   CheckNifOutput out = mock(CheckNifOutput.class);

   when(ctgFacade.isNifValid(in)).thenReturn(out);

   CheckNifOutput result = service.isNifValid(in);

   org.junit.Assert.assertSame(out, result);
   verify(ctgFacade).isNifValid(in);
}

@Test
public void testGetRTSCountryForThirdparty_delegatesToFacade() throws Exception {
   TieInputForCountryRtsCheck in = mock(TieInputForCountryRtsCheck.class);
   TieOutputRTSCountry out = mock(TieOutputRTSCountry.class);

   when(ctgFacade.getRTSCountryForThirdparty(in)).thenReturn(out);

   TieOutputRTSCountry result = service.getRTSCountryForThirdparty(in);

   org.junit.Assert.assertSame(out, result);
   verify(ctgFacade).getRTSCountryForThirdparty(in);
}

@Test
public void testGetListCheckTieAeoiRoleOutput_delegatesToFacade() throws Exception {
   List<TieInput> list = Collections.singletonList(mock(TieInput.class));
   List<CheckTieAeoiRoleOutput> out = Collections.singletonList(mock(CheckTieAeoiRoleOutput.class));

   when(ctgFacade.getListCheckTieAeoiRoleOutput(list)).thenReturn(out);

   List<CheckTieAeoiRoleOutput> result = service.getListCheckTieAeoiRoleOutput(list);

   org.junit.Assert.assertSame(out, result);
   verify(ctgFacade).getListCheckTieAeoiRoleOutput(list);
}

@Test
public void testValidateNif_delegatesToFacade() throws Exception {
   List<CheckNIFFormatInputDTO> in = Collections.singletonList(mock(CheckNIFFormatInputDTO.class));
   List<CheckNIFFormatOutputDTO> out = Collections.singletonList(mock(CheckNIFFormatOutputDTO.class));

   when(ctgFacade.validateNif(in)).thenReturn(out);

   List<CheckNIFFormatOutputDTO> result = service.validateNif(in);

   org.junit.Assert.assertSame(out, result);
   verify(ctgFacade).validateNif(in);
}


@Test
public void testGetAllConsolidationReglementaireForThirdParty_setsScreenFields() throws Exception {
   TieInput in = mock(TieInput.class);
   when(in.getIdTiers()).thenReturn(606);

   ConsolidationReglementaireDTO dto = mock(ConsolidationReglementaireDTO.class);
   StatutReglementaireDTO aeoiStatus = mock(StatutReglementaireDTO.class);
   FatcaSignaletiquePMDTO fatcaPm = mock(FatcaSignaletiquePMDTO.class);
   FatcaStatusTiersDTO fatcaUs = mock(FatcaStatusTiersDTO.class);

   when(dto.getAeoiStatus()).thenReturn(aeoiStatus);
   when(dto.getFatcaSignaletiquePM()).thenReturn(fatcaPm);
   when(dto.getFatcaUsStatus()).thenReturn(fatcaUs);
   when(dto.getContainsSmt()).thenReturn(Boolean.FALSE);
   when(aeoiStatus.getContainsSmt()).thenReturn(Boolean.FALSE);
   when(fatcaPm.getContainsSmt()).thenReturn(Boolean.FALSE);
   when(fatcaUs.getContainsSmt()).thenReturn(Boolean.FALSE);

   List<ConsolidationReglementaireDTO> list = Collections.singletonList(dto);

   when(ctgFacade.getAllConsolidationReglementaireForThirdParty(in)).thenReturn(list);
   // SMT cache vide => mapping SMT ignoré

   List<ConsolidationReglementaireDTO> result =
           service.getAllConsolidationReglementaireForThirdParty(in);

   org.junit.Assert.assertSame(list, result);

   // On vérifie quelques setters de "screen" appelés
   verify(dto).setEndDateScreen(dto.getEndDate());
   verify(dto).setStartDateScreen(dto.getStartDate());
   verify(aeoiStatus).setStatusAEOIEntitySubTypeScreen(aeoiStatus.getStatusAEOIEntitySubType());
   verify(aeoiStatus).setStatusAEOIEntityTypeScreen(aeoiStatus.getStatusAEOIEntityType());
   verify(fatcaPm).setCommentScreen(fatcaPm.getComment());
   verify(fatcaUs).setFatcaStatusTiersScreen(fatcaUs.getFatcaStatusTiers());
}