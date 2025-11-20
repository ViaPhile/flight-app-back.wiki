private void invokeManageContractCoffre(ServiceFacadeImpl target, List<Role> page) throws Exception {
    java.lang.reflect.Method m = ServiceFacadeImpl.class
            .getDeclaredMethod("manageContractCoffre", List.class);
    m.setAccessible(true);
    m.invoke(target, page);
}


@Test
public void testManageContractCoffre_withEmptyPage_doesNothing() throws Exception {
    List<Role> page = Collections.emptyList();

    // when
    invokeManageContractCoffre(service, page);

    // then
    // aucune interaction avec servicesContractManagement
    verify(servicesContractManagement, never())
            .getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class));
}


@Test
public void testManageContractCoffre_noContracts_doesNotSetContainsCoffre() throws Exception {
    Role role = mock(Role.class);
    when(role.getIdRacine()).thenReturn(123);
    when(role.getIdTiers()).thenReturn(456);

    List<Role> page = Collections.singletonList(role);

    // Le service retourne une liste vide
    when(servicesContractManagement.getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class)))
            .thenReturn(Collections.<SafeDepositBoxContract>emptyList());

    // when
    invokeManageContractCoffre(service, page);

    // then
    verify(servicesContractManagement).getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class));
    verify(role, never()).setContainsCoffre(Boolean.TRUE);
}


@Test
public void testManageContractCoffre_withContracts_setsContainsCoffreTrue() throws Exception {
    Role role = mock(Role.class);
    when(role.getIdRacine()).thenReturn(123);
    when(role.getIdTiers()).thenReturn(456);

    List<Role> page = Collections.singletonList(role);

    // Le service retourne une liste NON vide
    List<SafeDepositBoxContract> contracts =
            Collections.singletonList(mock(SafeDepositBoxContract.class));
    when(servicesContractManagement.getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class)))
            .thenReturn(contracts);

    // when
    invokeManageContractCoffre(service, page);

    // then
    verify(servicesContractManagement).getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class));
    verify(role).setContainsCoffre(Boolean.TRUE);
}

@Test
public void testManageContractCoffre_whenServiceThrowsRsaFaultException_wrapsInArtException() throws Exception {
    Role role = mock(Role.class);
    when(role.getIdRacine()).thenReturn(123);
    when(role.getIdTiers()).thenReturn(456);

    List<Role> page = Collections.singletonList(role);

    when(servicesContractManagement.getListSafeDepositBoxContracts(any(SafeDepositBoxContractRequest.class)))
            .thenThrow(new RsaFaultException("technical error"));

    try {
        invokeManageContractCoffre(service, page);
        org.junit.Assert.fail("ArtException expected");
    } catch (java.lang.reflect.InvocationTargetException ite) {
        Throwable cause = ite.getCause();
        org.junit.Assert.assertTrue(cause instanceof ArtException);
    }
}


