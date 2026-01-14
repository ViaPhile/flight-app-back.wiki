package lu.bgl.art.main.facade.helper;

import lu.bgl.art.main.dto.SMTOutput;
import lu.bgl.art.main.dto.SMTOutput.SmtState;
import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;
import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;
import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;
import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;
import lu.bgl.art.main.dto.helper.StringHelper;
import lu.bgl.art.main.facade.ServiceFacadeImpl.ClField;
import org.apache.commons.collections.CollectionUtils;
import org.joda.time.LocalDate;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import javax.validation.constraints.Size;
import java.lang.reflect.Field;
import java.util.List;

/**
 * Helper pour le mapping des SMT vers les DTOs.
 * Centralise toute la logique de mapping et de gestion des SMT.
 */
public class SmtMappingHelper {
    
    private static final Logger LOGGER = LoggerFactory.getLogger(SmtMappingHelper.class);
    private static final String ERROR_MAP_SMT = "Une erreur est survenue lors du mapping des SMT. ID = ";
    private static final String REF_ATB = "Ref Atb = {}";
    
    private final List<String> employeSER;
    
    public SmtMappingHelper(List<String> employeSER) {
        this.employeSER = employeSER;
    }

    /**
     * Mappe les SMT vers un DTO de consolidation réglementaire.
     * 
     * @param dto Le DTO de consolidation à enrichir
     * @param smtList La liste des SMT à mapper
     * @param fieldResolver Le resolver pour récupérer les champs annotés
     */
    public void mapSmtToConsolidationDto(ConsolidationReglementaireDTO dto, 
                                          List<SMTOutput> smtList,
                                          SmtFieldResolver fieldResolver) {
        if (CollectionUtils.isEmpty(smtList)) {
            return;
        }

        for (SMTOutput smt : smtList) {
            if (!isSmtValid(smt)) {
                continue;
            }

            if (LOGGER.isDebugEnabled()) {
                LOGGER.debug(REF_ATB, smt.getReferenceAttributSMT());
            }

            try {
                mapSmtToMatchingDto(dto, smt, fieldResolver);
            } catch (Exception e) {
                LOGGER.error(ERROR_MAP_SMT + dto.getReference(), e);
            }
        }
    }

    /**
     * Détermine quel sous-DTO doit recevoir la SMT et effectue le mapping.
     */
    private void mapSmtToMatchingDto(ConsolidationReglementaireDTO dto, 
                                       SMTOutput smt,
                                       SmtFieldResolver fieldResolver) 
            throws IllegalAccessException, NoSuchFieldException {
        
        String refTech = smt.getReferenceTechniqueSMT();
        String refAtb = smt.getReferenceAttributSMT();

        if (refTech.equals(dto.getReference())) {
            mapSmtToDto(dto, smt, refAtb, fieldResolver, Boolean.TRUE);
        } else if (refTech.equals(dto.getAeoiStatus().getReference())) {
            mapSmtToDto(dto.getAeoiStatus(), smt, refAtb, fieldResolver, Boolean.TRUE);
        } else if (refTech.equals(dto.getFatcaSignaletiquePM().getReference())) {
            mapSmtToDto(dto.getFatcaSignaletiquePM(), smt, refAtb, fieldResolver, Boolean.TRUE);
        } else if (refTech.equals(dto.getFatcaUsStatus().getReference())) {
            mapSmtToDto(dto.getFatcaUsStatus(), smt, refAtb, fieldResolver, Boolean.TRUE);
        }
    }

    /**
     * Mappe une SMT vers un DTO générique.
     * Méthode centrale de mapping utilisable pour tous les types de DTO.
     * 
     * @param targetDto L'objet DTO cible
     * @param smt La SMT à mapper
     * @param refAtb La référence de l'attribut
     * @param fieldResolver Le resolver pour obtenir les informations de champ
     * @param isPM Indique si c'est un tiers PM
     */
    public void mapSmtToDto(Object targetDto, 
                             SMTOutput smt, 
                             String refAtb,
                             SmtFieldResolver fieldResolver,
                             Boolean isPM) 
            throws IllegalAccessException, NoSuchFieldException {
        
        ClField clField = fieldResolver.getField(refAtb, isPM);
        
        if (!isDtoMatchingField(targetDto, clField)) {
            return;
        }

        Field field = clField.getF();
        boolean initialAccessibility = field.isAccessible();
        
        try {
            field.setAccessible(true);
            
            DtoFieldSet fieldSet = createFieldSet(field, clField.getCl());
            fieldSet.setAllAccessible(true);

            // Mapping des valeurs
            transferFieldValue(field, targetDto, fieldSet.getModifiedField());
            setSmtOldValue(field, targetDto, smt, fieldSet);
            setValidationStatus(targetDto, smt, fieldSet.getValidationField());
            setTooltip(targetDto, smt, fieldSet.getTooltipField());

            // Mise à jour des flags
            updateSmtFlags(targetDto, clField.getCl(), smt);
            
        } finally {
            field.setAccessible(initialAccessibility);
        }
    }

    /**
     * Vérifie si une SMT est valide pour le mapping.
     */
    private boolean isSmtValid(SMTOutput smt) {
        return smt != null 
            && smt.getReferenceAttributSMT() != null 
            && smt.getReferenceTechniqueSMT() != null;
    }

    /**
     * Vérifie si le DTO cible correspond au champ annoté.
     */
    private boolean isDtoMatchingField(Object targetDto, ClField clField) {
        return clField != null && clField.getCl().equals(targetDto.getClass());
    }

    /**
     * Transfère la valeur actuelle du champ vers le champ "modified".
     */
    private void transferFieldValue(Field field, Object dto, Field modifiedField) 
            throws IllegalAccessException {
        Object currentValue = field.get(dto);
        if (currentValue != null) {
            modifiedField.set(dto, currentValue);
        }
    }

    /**
     * Positionne l'ancienne valeur de la SMT dans le champ.
     */
    private void setSmtOldValue(Field field, Object dto, SMTOutput smt, DtoFieldSet fieldSet) 
            throws IllegalAccessException {
        Object castValue = castSmtValue(smt.getLibelleAncienneValeurSMT(), field);
        field.set(dto, castValue);
    }

    /**
     * Positionne le statut de validation.
     */
    private void setValidationStatus(Object dto, SMTOutput smt, Field validationField) 
            throws IllegalAccessException {
        boolean isValidated = SmtState.VALI.getCode().equals(smt.getCodeEtatSMT());
        validationField.set(dto, isValidated);
    }

    /**
     * Positionne le tooltip contenant la SMT.
     */
    private void setTooltip(Object dto, SMTOutput smt, Field tooltipField) 
            throws IllegalAccessException {
        tooltipField.set(dto, smt);
    }

    /**
     * Met à jour les flags du DTO (containsSmt, containsEssentialData).
     */
    private void updateSmtFlags(Object dto, Class<?> dtoClass, SMTOutput smt) 
            throws NoSuchFieldException, IllegalAccessException {
        
        boolean isValidated = SmtState.VALI.getCode().equals(smt.getCodeEtatSMT());
        
        if (!isValidated) {
            updateContainsSmtFlag(dto, dtoClass);
        }
        
        if (isEmployeSER(smt)) {
            updateContainsEssentialDataFlag(dto, dtoClass);
        }
    }

    /**
     * Met à jour le flag containsSmt.
     */
    private void updateContainsSmtFlag(Object dto, Class<?> dtoClass) 
            throws NoSuchFieldException, IllegalAccessException {
        
        Field containsSmtField = dtoClass.getDeclaredField("containsSmt");
        containsSmtField.setAccessible(true);
        
        Boolean currentValue = (Boolean) containsSmtField.get(dto);
        if (Boolean.FALSE.equals(currentValue)) {
            containsSmtField.set(dto, Boolean.TRUE);
        }
    }

    /**
     * Met à jour le flag containsEssentialData.
     */
    private void updateContainsEssentialDataFlag(Object dto, Class<?> dtoClass) 
            throws NoSuchFieldException, IllegalAccessException {
        
        try {
            Field essentialDataField = dtoClass.getDeclaredField("containsEssentialData");
            essentialDataField.setAccessible(true);
            essentialDataField.set(dto, Boolean.TRUE);
        } catch (NoSuchFieldException e) {
            // Le champ n'existe pas pour ce DTO
            LOGGER.trace("Field containsEssentialData not found for class {}", dtoClass.getName());
        }
    }

    /**
     * Vérifie si l'utilisateur de la SMT est un employé SER.
     */
    private boolean isEmployeSER(SMTOutput smt) {
        return employeSER != null && employeSER.contains(smt.getUtilisateurSer());
    }

    /**
     * Cast une valeur String vers le type attendu par le champ.
     * 
     * @param value La valeur à caster
     * @param field Le champ cible
     * @return La valeur castée ou null
     */
    public Object castSmtValue(String value, Field field) {
        if (value == null) {
            return null;
        }

        Class<?> fieldType = field.getType();
        int maxLength = getMaxLength(field);

        try {
            if (fieldType.equals(String.class)) {
                return castToString(value, maxLength);
            }
            if (fieldType.equals(Boolean.class)) {
                return Boolean.parseBoolean(value);
            }
            if (fieldType.equals(Integer.class)) {
                return Integer.parseInt(value);
            }
            if (fieldType.equals(LocalDate.class)) {
                return castToLocalDate(value);
            }
        } catch (Exception e) {
            LOGGER.error("Erreur lors du cast de la valeur SMT: " + value, e);
        }
        
        return null;
    }

    /**
     * Cast vers String avec gestion de la longueur max.
     */
    private String castToString(String value, int maxLength) {
        // Valeur null pour un dataset
        if ("0000".equals(value)) {
            return null;
        }
        
        if (maxLength > 0 && value.length() > maxLength) {
            return value.substring(0, maxLength);
        }
        
        return value;
    }

    /**
     * Cast vers LocalDate.
     */
    private LocalDate castToLocalDate(String value) {
        if ("01.01.0001".equals(value) || value.length() == 1 || value.isEmpty()) {
            return null;
        }
        
        if (value.contains(".")) {
            String[] dateParts = value.split("\\.");
            return new LocalDate(
                Integer.parseInt(dateParts[2]), 
                Integer.parseInt(dateParts[1]), 
                Integer.parseInt(dateParts[0])
            );
        }
        
        return new LocalDate(value);
    }

    /**
     * Récupère la longueur maximale d'un champ via l'annotation @Size.
     */
    private int getMaxLength(Field field) {
        Size sizeAnnotation = field.getAnnotation(Size.class);
        return sizeAnnotation != null ? sizeAnnotation.max() : 0;
    }

    /**
     * Crée un ensemble de champs pour un DTO (modified, validation, tooltip).
     */
    private DtoFieldSet createFieldSet(Field originalField, Class<?> dtoClass) 
            throws NoSuchFieldException {
        
        String fieldName = originalField.getName();
        
        Field modifiedField = dtoClass.getDeclaredField(fieldName + StringHelper.MODIFIED);
        Field validationField = dtoClass.getDeclaredField(fieldName + StringHelper.VALIDATION);
        Field tooltipField = dtoClass.getDeclaredField(fieldName + StringHelper.TOOLTIP);
        
        return new DtoFieldSet(modifiedField, validationField, tooltipField);
    }

    /**
     * Classe interne pour regrouper les champs d'un DTO.
     */
    private static class DtoFieldSet {
        private final Field modifiedField;
        private final Field validationField;
        private final Field tooltipField;

        public DtoFieldSet(Field modifiedField, Field validationField, Field tooltipField) {
            this.modifiedField = modifiedField;
            this.validationField = validationField;
            this.tooltipField = tooltipField;
        }

        public void setAllAccessible(boolean accessible) {
            modifiedField.setAccessible(accessible);
            validationField.setAccessible(accessible);
            tooltipField.setAccessible(accessible);
        }

        public Field getModifiedField() {
            return modifiedField;
        }

        public Field getValidationField() {
            return validationField;
        }

        public Field getTooltipField() {
            return tooltipField;
        }
    }
}

package lu.bgl.art.main.facade.helper;

import lu.bgl.art.main.facade.ServiceFacadeImpl.ClField;

/**
 * Interface pour résoudre les champs annotés @MappingSmt.
 */
public interface SmtFieldResolver {
    /**
     * Récupère le champ correspondant à une référence attribut SMT.
     * 
     * @param refAtb La référence de l'attribut
     * @param isPM Indique si c'est un tiers PM
     * @return Le champ trouvé ou null
     */
    ClField getField(String refAtb, Boolean isPM);
}


package lu.bgl.art.main.facade.helper;

import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;
import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;
import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;
import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;

/**
 * Helper pour l'initialisation des champs écran des DTOs.
 */
public class DtoScreenFieldInitializer {

    /**
     * Initialise tous les champs écran d'un DTO de consolidation réglementaire.
     */
    public void initializeConsolidationScreenFields(ConsolidationReglementaireDTO dto) {
        initializeMainFields(dto);
        initializeAeoiStatusFields(dto.getAeoiStatus());
        initializeFatcaSignaletiquePMFields(dto.getFatcaSignaletiquePM());
        initializeFatcaUsStatusFields(dto.getFatcaUsStatus());
    }

    /**
     * Initialise les champs principaux.
     */
    private void initializeMainFields(ConsolidationReglementaireDTO dto) {
        dto.setEndDateScreen(dto.getEndDate());
        dto.setStartDateScreen(dto.getStartDate());
    }

    /**
     * Initialise les champs AEOI Status.
     */
    private void initializeAeoiStatusFields(StatutReglementaireDTO aeoiStatus) {
        aeoiStatus.setStatusAEOIEntitySubTypeScreen(aeoiStatus.getStatusAEOIEntitySubType());
        aeoiStatus.setStatusAEOIEntityTypeScreen(aeoiStatus.getStatusAEOIEntityType());
    }

    /**
     * Initialise les champs FATCA Signaletique PM.
     */
    private void initializeFatcaSignaletiquePMFields(FatcaSignaletiquePMDTO fatcaPm) {
        fatcaPm.setCommentScreen(fatcaPm.getComment());
        fatcaPm.setControllingPersonsScreen(fatcaPm.getControllingPersons());
        fatcaPm.setEntityInvestScreen(fatcaPm.getEntityInvest());
        fatcaPm.setGiinScreen(fatcaPm.getGiin());
        fatcaPm.setGiinSpScreen(fatcaPm.getGiinSp());
        fatcaPm.setIsUSResidentScreen(fatcaPm.getIsUSResident());
        fatcaPm.setSpecificCodeUSAScreen(fatcaPm.getSpecificCodeUSA());
        fatcaPm.setWaitingGiinScreen(fatcaPm.getWaitingGiin());
    }

    /**
     * Initialise les champs FATCA US Status.
     */
    private void initializeFatcaUsStatusFields(FatcaStatusTiersDTO fatcaUsStatus) {
        fatcaUsStatus.setFatcaStatusTiersScreen(fatcaUsStatus.getFatcaStatusTiers());
        fatcaUsStatus.setStatusFatcaUSEntityTypeScreen(fatcaUsStatus.getStatusFatcaUSEntityType());
    }
}









