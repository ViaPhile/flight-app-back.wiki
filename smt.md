private void manageSmtOutputList(Role r, List<SMTOutput> arrayListOut) {
    for (SMTOutput item : arrayListOut) {
        try {
            processSmtItem(r, item);
        } catch (Exception e) {
            LOGGER.error(ERROR_MAP_SMT + r.getIdRacine(), e);
        }
    }
}

private void processSmtItem(Role r, SMTOutput item) throws IllegalAccessException, NoSuchFieldException {
    String refAtb = item.getReferenceAttributSMT();
    if (refAtb == null) {
        return;
    }

    String refTech = item.getReferenceTechniqueSMT();
    if (refTech == null || !(refTech.equals(r.getRfRole()) || refTech.equals("0" + r.getIdTiers2()))) {
        return;
    }

    if (LOGGER.isDebugEnabled()) {
        LOGGER.debug(REF_ATB, refAtb);
    }

    ClField f = getField(refAtb, Boolean.FALSE);
    if (f == null || !f.getCl().equals(r.getClass())) {
        return;
    }

    boolean containSMT = mapFieldAndCheckSmt(r, item, f);

    // si l'information SMT n'as pas encore été renseigné alors on la rensigne
    if (Boolean.FALSE.equals(r.getContainsSmt()) && containSMT) {
        r.setContainsSmt(Boolean.TRUE);
    }
}

private boolean mapFieldAndCheckSmt(Role r, SMTOutput item, ClField f) throws IllegalAccessException, NoSuchFieldException {
    Field field = f.getF();
    field.setAccessible(true);
    Field modifiedField = f.getCl().getDeclaredField(field.getName() + StringHelper.MODIFIED);
    Field validationField = f.getCl().getDeclaredField(field.getName() + StringHelper.VALIDATION);
    Field tooltipField = f.getCl().getDeclaredField(field.getName() + StringHelper.TOOLTIP);

    modifiedField.setAccessible(true);
    validationField.setAccessible(true);
    tooltipField.setAccessible(true);

    return isContainSMT(r, item, f, field, modifiedField, validationField, tooltipField, false);
}