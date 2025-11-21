@Test
public void testGetNature_whenChiffre_returnsCHIF() {
    Nature result = ModifCP.getNature(RelationClass.CHIFFRE.getCode());

    Assert.assertEquals(Nature.CHIF, result);
}

@Test
public void testGetNature_whenCompteDiscret_returnsDISC() {
    Nature result = ModifCP.getNature(RelationClass.COMPTEDISCRET.getCode());

    Assert.assertEquals(Nature.DISC, result);
}

@Test
public void testGetNature_whenOther_returnsNOMI() {
    Nature result = ModifCP.getNature(RelationClass.STANDARD.getCode());

    Assert.assertEquals(Nature.NOMI, result);
}


@Test
public void testGetSignTypeCode_withLength4_returnsFirst3Chars() {
    ModifCP modifCP = new ModifCP();

    String code = invokePrivateGetSignTypeCode(modifCP, "INDI");

    Assert.assertEquals("IND", code);
}

@Test
public void testGetSignTypeCode_withShorterString_returnsEmpty() {
    ModifCP modifCP = new ModifCP();

    String code = invokePrivateGetSignTypeCode(modifCP, "AB");

    Assert.assertEquals("", code);
}

/**
 * helper réflexion pour appeler getSignTypeCode
 */
private String invokePrivateGetSignTypeCode(ModifCP target, String arg) {
    try {
        Method m = ModifCP.class.getDeclaredMethod("getSignTypeCode", String.class);
        m.setAccessible(true);
        return (String) m.invoke(target, arg);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}


@Test
public void testIsMandatoryLight_adminNonSign98_returnsTrue() {
    Role role = new Role();
    role.setRoleIdentifier(Identifier.ADMIN_NON_SIGN98.getCode());
    role.setIsIntermChaineDetention(false);

    boolean result = invokePrivateIsMandatoryLight(role);

    Assert.assertTrue(result);
}

@Test
public void testIsMandatoryLight_adminNonSign88_returnsTrue() {
    Role role = new Role();
    role.setRoleIdentifier(Identifier.ADMIN_NON_SIGN88.getCode());
    role.setIsIntermChaineDetention(false);

    boolean result = invokePrivateIsMandatoryLight(role);

    Assert.assertTrue(result);
}

@Test
public void testIsMandatoryLight_actionnaireWithoutInterm_returnsFalse() {
    Role role = new Role();
    role.setRoleIdentifier(Identifier.ACTIONNAIRE.getCode());
    role.setIsIntermChaineDetention(false);

    boolean result = invokePrivateIsMandatoryLight(role);

    Assert.assertFalse(result);
}

@Test
public void testIsMandatoryLight_actionnaireWithInterm_returnsTrue() {
    Role role = new Role();
    role.setRoleIdentifier(Identifier.ACTIONNAIRE.getCode());
    role.setIsIntermChaineDetention(true);

    boolean result = invokePrivateIsMandatoryLight(role);

    Assert.assertTrue(result);
}

/**
 * helper réflexion pour isMandatoryLight
 */
private boolean invokePrivateIsMandatoryLight(Role role) {
    try {
        Method m = ModifCP.class.getDeclaredMethod("isMandatoryLight", Role.class);
        m.setAccessible(true);
        return (Boolean) m.invoke(null, role); // méthode static
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}

@Test
public void testCheckEndType_withRcid_setsForbiddenError() {
    Role role = new Role();
    role.setTypeFinProcModified(EndType.RCID.getCode());

    @SuppressWarnings("unchecked")
    DtoBox<Object> box = Mockito.mock(DtoBox.class);

    invokePrivateCheckEndType(role, box);

    InOrder inOrder = inOrder(box);
    inOrder.verify(box).setExternalErrorMessages(null);
    inOrder.verify(box).setExternalErrorMessages(I18N.get().getString(ModifCP.ERROR_FORBIDDEN_VALUE));
}

@Test
public void testCheckEndType_withOtherType_noError() {
    Role role = new Role();
    role.setTypeFinProcModified("OTHER");

    @SuppressWarnings("unchecked")
    DtoBox<Object> box = Mockito.mock(DtoBox.class);

    invokePrivateCheckEndType(role, box);

    // seule la remise à null doit être appelée
    verify(box).setExternalErrorMessages(null);
    verify(box, times(1)).setExternalErrorMessages(any());
}

/**
 * helper réflexion pour checkEndType
 */
private void invokePrivateCheckEndType(Role role, DtoBox<?> box) {
    try {
        Method m = ModifCP.class.getDeclaredMethod("checkEndType", Role.class, DtoBox.class);
        m.setAccessible(true);
        m.invoke(null, role, box); // méthode static
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}


@Test
public void testErrorRole_withNullRoles_returnsFalse() {
    ModifCP modifCP = new ModifCP();

    boolean result = invokePrivateErrorRole(modifCP, null);

    Assert.assertFalse(result);
}

@Test
public void testErrorRole_withoutRcid_returnsFalse() {
    ModifCP modifCP = new ModifCP();

    Role r1 = new Role();
    r1.setTypeFinProcModified("OTHER");

    boolean result = invokePrivateErrorRole(modifCP, Collections.singletonList(r1));

    Assert.assertFalse(result);
}

@Test
public void testErrorRole_withRcid_returnsTrue() {
    ModifCP modifCP = new ModifCP();

    Role r1 = new Role();
    r1.setTypeFinProcModified(EndType.RCID.getCode());

    boolean result = invokePrivateErrorRole(modifCP, Collections.singletonList(r1));

    Assert.assertTrue(result);
}

/**
 * helper réflexion pour errorRole
 */
@SuppressWarnings("unchecked")
private boolean invokePrivateErrorRole(ModifCP target, List<Role> roles) {
    try {
        Method m = ModifCP.class.getDeclaredMethod("errorRole", List.class);
        m.setAccessible(true);
        return (Boolean) m.invoke(target, roles);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}


@Test
public void testCheckRelationClass_whenInterne_setsErrorAndReturnsFalse() {
    ModifCP modifCP = new ModifCP();

    PrimaryContract cp = Mockito.mock(PrimaryContract.class);
    when(cp.getRelationClass()).thenReturn(RelationClass.INTERNE.getCode());
    setField(modifCP, "aCp", cp);
    setField(modifCP, "aRelationClassAvantModification", RelationClass.STANDARD.getCode());

    @SuppressWarnings("unchecked")
    DtoBox<PrimaryContract> box = Mockito.mock(DtoBox.class);

    boolean result = invokePrivateCheckRelationClass(modifCP, box);

    Assert.assertFalse(result);
    verify(box).setExternalErrorMessages(I18N.get().getString(ModifCP.ERROR_FORBIDDEN_VALUE));
}

@Test
public void testCheckRelationClass_whenChiffreFromStandard_setsErrorAndReturnsFalse() {
    ModifCP modifCP = new ModifCP();

    PrimaryContract cp = Mockito.mock(PrimaryContract.class);
    when(cp.getRelationClass()).thenReturn(RelationClass.CHIFFRE.getCode());
    setField(modifCP, "aCp", cp);
    setField(modifCP, "aRelationClassAvantModification", RelationClass.STANDARD.getCode());

    @SuppressWarnings("unchecked")
    DtoBox<PrimaryContract> box = Mockito.mock(DtoBox.class);

    boolean result = invokePrivateCheckRelationClass(modifCP, box);

    Assert.assertFalse(result);
    verify(box).setExternalErrorMessages(I18N.get().getString(ModifCP.ERROR_FORBIDDEN_VALUE));
}

@Test
public void testCheckRelationClass_whenOrigineFinancierAndNotPM_setsErrorAndReturnsFalse() {
    ModifCP modifCP = new ModifCP();

    PrimaryContract cp = Mockito.mock(PrimaryContract.class);
    when(cp.getRelationClass()).thenReturn(RelationClass.ORIGINEFINANCIER.getCode());
    when(cp.getTypePrimaryContract()).thenReturn(Type.PP.getCode());
    setField(modifCP, "aCp", cp);
    setField(modifCP, "aRelationClassAvantModification", RelationClass.STANDARD.getCode());

    @SuppressWarnings("unchecked")
    DtoBox<PrimaryContract> box = Mockito.mock(DtoBox.class);

    boolean result = invokePrivateCheckRelationClass(modifCP, box);

    Assert.assertFalse(result);
    verify(box).setExternalErrorMessages(I18N.get().getString("error.relationClass"));
}

@Test
public void testCheckRelationClass_whenStandardToStandard_returnsTrueAndNoError() {
    ModifCP modifCP = new ModifCP();

    PrimaryContract cp = Mockito.mock(PrimaryContract.class);
    when(cp.getRelationClass()).thenReturn(RelationClass.STANDARD.getCode());
    when(cp.getTypePrimaryContract()).thenReturn(Type.PM.getCode());
    setField(modifCP, "aCp", cp);
    setField(modifCP, "aRelationClassAvantModification", RelationClass.STANDARD.getCode());

    @SuppressWarnings("unchecked")
    DtoBox<PrimaryContract> box = Mockito.mock(DtoBox.class);

    boolean result = invokePrivateCheckRelationClass(modifCP, box);

    Assert.assertTrue(result);
    verify(box).setExternalErrorMessages(null);
}

/**
 * helper réflexion pour checkRelationClass
 */
private boolean invokePrivateCheckRelationClass(ModifCP target, DtoBox<PrimaryContract> box) {
    try {
        Method m = ModifCP.class.getDeclaredMethod("checkRelationClass", DtoBox.class);
        m.setAccessible(true);
        return (Boolean) m.invoke(target, box);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}

/**
 * helper pour setter un champ privé
 */
private void setField(Object target, String fieldName, Object value) {
    try {
        Field f = target.getClass().getDeclaredField(fieldName);
        f.setAccessible(true);
        f.set(target, value);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}

@Test
public void testCheckRelationType_whenIndiAndMoreThanOneTitu_setsError() {
    ModifCP modifCP = new ModifCP();

    PrimaryContract cp = Mockito.mock(PrimaryContract.class);
    when(cp.getRelationType()).thenReturn(RelationType.INDI.getCode());
    setField(modifCP, "aCp", cp);

    // rôles : 2 titulaires actifs
    Role r1 = new Role();
    r1.setRoleIdentifier(Identifier.TITU.getCode());
    Role r2 = new Role();
    r2.setRoleIdentifier(Identifier.TITU.getCode());
    List<Role> roles = Arrays.asList(r1, r2);

    @SuppressWarnings("unchecked")
    DtoBox<PrimaryContract> box = Mockito.mock(DtoBox.class);

    try (MockedStatic<ArtContext> ctx = Mockito.mockStatic(ArtContext.class)) {
        ArtContext context = Mockito.mock(ArtContext.class);
        ctx.when(ArtContext::getInstance).thenReturn(context);
        when(context.getCurrentActivRoles()).thenReturn(roles);

        invokePrivateCheckRelationType(modifCP, box);

        // signTypeCode mis à jour
        verify(cp).setSignTypeCode("IND");
        // erreur posée
        verify(box).setExternalErrorMessages(I18N.get().getString("error.relationType"));
    }
}

@Test
public void testCheckRelationType_whenIndiAndOneTitu_noError() {
    ModifCP modifCP = new ModifCP();

    PrimaryContract cp = Mockito.mock(PrimaryContract.class);
    when(cp.getRelationType()).thenReturn(RelationType.INDI.getCode());
    setField(modifCP, "aCp", cp);

    Role r1 = new Role();
    r1.setRoleIdentifier(Identifier.TITU.getCode());
    List<Role> roles = Collections.singletonList(r1);

    @SuppressWarnings("unchecked")
    DtoBox<PrimaryContract> box = Mockito.mock(DtoBox.class);

    try (MockedStatic<ArtContext> ctx = Mockito.mockStatic(ArtContext.class)) {
        ArtContext context = Mockito.mock(ArtContext.class);
        ctx.when(ArtContext::getInstance).thenReturn(context);
        when(context.getCurrentActivRoles()).thenReturn(roles);

        invokePrivateCheckRelationType(modifCP, box);

        verify(cp).setSignTypeCode("IND");
        // pas d’erreur
        verify(box).setExternalErrorMessages(null);
    }
}

/**
 * helper réflexion pour checkRelationType
 */
private void invokePrivateCheckRelationType(ModifCP target, DtoBox<PrimaryContract> box) {
    try {
        Method m = ModifCP.class.getDeclaredMethod("checkRelationType", DtoBox.class);
        m.setAccessible(true);
        m.invoke(target, box);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}


@Test
public void testHasValidationErrors_whenNoFlagsAndNoErrors_returnsFalse() {
    ModifCP modifCP = new ModifCP();

    // tous les flags à false
    setField(modifCP, "errorUseFormTva", false);
    setField(modifCP, "errorUseForm", false);
    setField(modifCP, "errorRoutingType", false);
    setField(modifCP, "errorRoleStartEndDate", false);
    setField(modifCP, "errorRelationType", false);
    setField(modifCP, "errorRelationClass", false);
    setField(modifCP, "errorName", false);
    setField(modifCP, "errorTitle1", false);

    // pas de ValidationForm dans listForm
    @SuppressWarnings("unchecked")
    List<ValidationForm> listForm = (List<ValidationForm>) getField(modifCP, "listForm");
    listForm.clear();

    boolean result = modifCP.hasValidationErrors();

    Assert.assertFalse(result);
}

@Test
public void testHasValidationErrors_whenFlagErrorUseFormTrue_returnsTrue() {
    ModifCP modifCP = new ModifCP();

    setField(modifCP, "errorUseFormTva", true);

    boolean result = modifCP.hasValidationErrors();

    Assert.assertTrue(result);
}

/**
 * helper pour lire un champ privé
 */
private Object getField(Object target, String fieldName) {
    try {
        Field f = target.getClass().getDeclaredField(fieldName);
        f.setAccessible(true);
        return f.get(target);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}


