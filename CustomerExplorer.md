@Override
public List<AuthorizedOverdraft> listAuthorizedOverdrafts(final String contractReference) throws RsaFaultException, IOException {

    if (contractReference == null || contractReference.trim().isEmpty()) {
        throw new IllegalArgumentException("Missing parameters");
    }

    List<AuthorizedOverdraftDto> authorizedOverdraftDtoList = myBatisServiceFacade.getAuthorizedOverdraftsByContractReference(contractReference);

    if (CollectionUtils.isEmpty(authorizedOverdraftDtoList)) {
        return Collections.emptyList();
    }

    return authorizedOverdraftDtoList.stream()
            .filter(Objects::nonNull)
            .map(item -> dozerBeanMapper.map(item, AuthorizedOverdraft.class))
            .collect(Collectors.toList());
}
