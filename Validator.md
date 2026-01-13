package lu.bgl.art.main.client.helper.smt;

import lu.bgl.art.main.client.ArtContext;
import lu.bgl.art.main.dto.SMTOutput;
import lu.fwk.rsa.gwt.dto.client.GwtAnnotatedDto;

import java.util.HashSet;
import java.util.Objects;
import java.util.Set;
import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * Classe responsable de la validation et de la gestion des SMT (Smart Modification Tracking)
 * sur les DTOs annotés.
 * 
 * Gère la validation récursive avec protection contre les cycles infinis.
 */
public class SMTValidator {
    
    private static final Logger LOGGER = Logger.getLogger(SMTValidator.class.getName());
    
    // Constantes
    private static final String VALIDATION_SUFFIX = "Validation";
    private static final String TOOLTIP_SUFFIX = "Tooltip";
    private static final String SMT_STATE_ARCHIVED = "ARCH";
    private static final int MAX_RECURSION_DEPTH = 50;
    
    /**
     * Contexte de validation pour suivre l'état pendant le parcours récursif
     */
    private static class ValidationContext {
        private final Set<Object> visitedDtos = new HashSet<>();
        private int currentDepth = 0;
        
        boolean shouldContinue() {
            return currentDepth < MAX_RECURSION_DEPTH;
        }
        
        void incrementDepth() {
            currentDepth++;
        }
        
        void decrementDepth() {
            currentDepth--;
        }
        
        boolean isAlreadyVisited(Object dto) {
            return !visitedDtos.add(dto);
        }
    }
    
    /**
     * Résultat de la vérification de validation SMT
     */
    public static class SMTValidationResult {
        private final boolean allValidated;
        private final String reason;
        private final String firstInvalidProperty;
        
        private SMTValidationResult(boolean allValidated, String reason, String firstInvalidProperty) {
            this.allValidated = allValidated;
            this.reason = reason;
            this.firstInvalidProperty = firstInvalidProperty;
        }
        
        public static SMTValidationResult success() {
            return new SMTValidationResult(true, null, null);
        }
        
        public static SMTValidationResult failure(String reason, String property) {
            return new SMTValidationResult(false, reason, property);
        }
        
        public boolean isAllValidated() {
            return allValidated;
        }
        
        public String getReason() {
            return reason;
        }
        
        public String getFirstInvalidProperty() {
            return firstInvalidProperty;
        }
    }
    
    /**
     * Résultat de la vérification de capacité de validation
     */
    public static class SMTValidationCapability {
        private final boolean canValidate;
        private final String reason;
        
        private SMTValidationCapability(boolean canValidate, String reason) {
            this.canValidate = canValidate;
            this.reason = reason;
        }
        
        public static SMTValidationCapability yes() {
            return new SMTValidationCapability(true, null);
        }
        
        public static SMTValidationCapability no(String reason) {
            return new SMTValidationCapability(false, reason);
        }
        
        public boolean canValidate() {
            return canValidate;
        }
        
        public String getReason() {
            return reason;
        }
    }
    
    /**
     * Valide ou invalide tous les SMT d'un DTO de manière récursive
     * 
     * @param dto DTO à traiter (non null)
     * @param validate true pour valider, false pour invalider
     * @throws IllegalArgumentException si dto est null
     * @throws IllegalStateException si la profondeur maximale est atteinte
     */
    public static void validateSMT(GwtAnnotatedDto dto, boolean validate) {
        Objects.requireNonNull(dto, "Le DTO ne peut pas être null");
        
        ValidationContext context = new ValidationContext();
        validateSMTRecursive(dto, validate, context);
    }
    
    /**
     * Méthode récursive interne avec protection contre les cycles
     */
    private static void validateSMTRecursive(GwtAnnotatedDto dto, boolean validate, ValidationContext context) {
        // Protection contre les cycles
        if (context.isAlreadyVisited(dto)) {
            LOGGER.fine("DTO déjà visité, évitement de cycle : " + dto.getClass().getSimpleName());
            return;
        }
        
        // Protection contre la profondeur excessive
        if (!context.shouldContinue()) {
            String error = "Profondeur maximale de récursion atteinte (" + MAX_RECURSION_DEPTH + ")";
            LOGGER.log(Level.SEVERE, error);
            throw new IllegalStateException(error);
        }
        
        context.incrementDepth();
        
        try {
            for (String propertyName : dto.getPropertyNames()) {
                if (isValidationProperty(propertyName)) {
                    processValidationProperty(dto, propertyName, validate);
                } else if (isNestedDto(dto, propertyName)) {
                    GwtAnnotatedDto nestedDto = dto.getPropertyValue(propertyName);
                    validateSMTRecursive(nestedDto, validate, context);
                }
            }
        } finally {
            context.decrementDepth();
        }
    }
    
    /**
     * Traite une propriété de validation SMT
     */
    private static void processValidationProperty(GwtAnnotatedDto dto, String validationProperty, boolean validate) {
        String tooltipProperty = validationProperty.replace(VALIDATION_SUFFIX, TOOLTIP_SUFFIX);
        SMTOutput tooltip = dto.getPropertyValue(tooltipProperty);
        
        if (tooltip == null) {
            return;
        }
        
        if (shouldValidateThisSMT(tooltip)) {
            dto.setPropertyValue(validationProperty, validate);
            LOGGER.fine(String.format("SMT %s: %s", 
                validate ? "validé" : "invalidé", 
                validationProperty));
        }
    }
    
    /**
     * Détermine si ce SMT doit être validé en fonction des règles métier
     */
    private static boolean shouldValidateThisSMT(SMTOutput tooltip) {
        // Ne pas valider si pas d'utilisateur SMT
        if (tooltip.getUtilisateurSMT() == null) {
            return false;
        }
        
        // Ne pas valider si c'est un SER et que l'utilisateur est le créateur
        if (tooltip.getIsSER() != null && tooltip.getIsSER()) {
            String currentUser = ArtContext.getInstance().getUniqueMatricule();
            String serUser = tooltip.getUtilisateurSer();
            
            if (serUser != null && serUser.equalsIgnoreCase(currentUser)) {
                return false;
            }
        }
        
        return true;
    }
    
    /**
     * Vérifie si tous les SMT d'un DTO sont validés
     * 
     * @param dto DTO à vérifier (non null)
     * @return Résultat détaillé de la validation
     * @throws IllegalArgumentException si dto est null
     */
    public static SMTValidationResult checkAllSMTValidated(GwtAnnotatedDto dto) {
        Objects.requireNonNull(dto, "Le DTO ne peut pas être null");
        
        ValidationContext context = new ValidationContext();
        return checkAllSMTValidatedRecursive(dto, context, "");
    }
    
    /**
     * Version legacy pour compatibilité
     * @deprecated Utiliser checkAllSMTValidated() qui retourne un résultat détaillé
     */
    @Deprecated
    public static boolean hasDtoAllSmtValidated(GwtAnnotatedDto dto) {
        return checkAllSMTValidated(dto).isAllValidated();
    }
    
    /**
     * Méthode récursive interne pour vérifier la validation
     */
    private static SMTValidationResult checkAllSMTValidatedRecursive(
            GwtAnnotatedDto dto, 
            ValidationContext context,
            String propertyPath) {
        
        // Protection contre les cycles
        if (context.isAlreadyVisited(dto)) {
            return SMTValidationResult.success();
        }
        
        // Protection contre la profondeur excessive
        if (!context.shouldContinue()) {
            return SMTValidationResult.failure(
                "Profondeur maximale atteinte", 
                propertyPath);
        }
        
        context.incrementDepth();
        
        try {
            for (String propertyName : dto.getPropertyNames()) {
                String currentPath = buildPropertyPath(propertyPath, propertyName);
                
                if (isValidationProperty(propertyName)) {
                    SMTValidationResult result = checkValidationProperty(dto, propertyName, currentPath);
                    if (!result.isAllValidated()) {
                        return result;
                    }
                } else if (isNestedDto(dto, propertyName)) {
                    GwtAnnotatedDto nestedDto = dto.getPropertyValue(propertyName);
                    SMTValidationResult result = checkAllSMTValidatedRecursive(
                        nestedDto, 
                        context, 
                        currentPath);
                    
                    if (!result.isAllValidated()) {
                        return result;
                    }
                }
            }
            
            return SMTValidationResult.success();
            
        } finally {
            context.decrementDepth();
        }
    }
    
    /**
     * Vérifie si une propriété de validation est valide
     */
    private static SMTValidationResult checkValidationProperty(
            GwtAnnotatedDto dto, 
            String validationProperty,
            String propertyPath) {
        
        String tooltipProperty = validationProperty.replace(VALIDATION_SUFFIX, TOOLTIP_SUFFIX);
        SMTOutput tooltip = dto.getPropertyValue(tooltipProperty);
        
        if (tooltip == null) {
            return SMTValidationResult.success();
        }
        
        // Ignorer les SMT archivés
        if (SMT_STATE_ARCHIVED.equals(tooltip.getCodeEtatSMT())) {
            return SMTValidationResult.success();
        }
        
        // Vérifier si le SMT nécessite une validation
        if (!shouldValidateThisSMT(tooltip)) {
            return SMTValidationResult.success();
        }
        
        // Vérifier si le SMT est validé
        Boolean isValidated = dto.getPropertyValue(validationProperty);
        if (!Boolean.TRUE.equals(isValidated)) {
            return SMTValidationResult.failure(
                "SMT non validé par l'utilisateur", 
                propertyPath);
        }
        
        // Vérifier s'il y a des modifications originales non résolues
        String modifiedProperty = validationProperty.replace(VALIDATION_SUFFIX, "Modified");
        Object originalValue = dto.getOriginalPropertyValue(modifiedProperty);
        if (originalValue != null) {
            return SMTValidationResult.failure(
                "Modifications originales non résolues", 
                propertyPath);
        }
        
        return SMTValidationResult.success();
    }
    
    /**
     * Vérifie si l'utilisateur courant peut valider au moins un SMT
     * 
     * @param dto DTO à vérifier (non null)
     * @return Capacité de validation avec raison
     * @throws IllegalArgumentException si dto est null
     */
    public static SMTValidationCapability checkCanValidateSMT(GwtAnnotatedDto dto) {
        Objects.requireNonNull(dto, "Le DTO ne peut pas être null");
        
        ValidationContext context = new ValidationContext();
        return checkCanValidateSMTRecursive(dto, context, "");
    }
    
    /**
     * Version legacy pour compatibilité
     * @deprecated Utiliser checkCanValidateSMT() qui retourne un résultat détaillé
     */
    @Deprecated
    public static boolean canValidateSMT(GwtAnnotatedDto dto) {
        return checkCanValidateSMT(dto).canValidate();
    }
    
    /**
     * Méthode récursive interne pour vérifier la capacité de validation
     */
    private static SMTValidationCapability checkCanValidateSMTRecursive(
            GwtAnnotatedDto dto, 
            ValidationContext context,
            String propertyPath) {
        
        // Protection contre les cycles
        if (context.isAlreadyVisited(dto)) {
            return SMTValidationCapability.yes();
        }
        
        // Protection contre la profondeur excessive
        if (!context.shouldContinue()) {
            return SMTValidationCapability.no(
                "Profondeur maximale atteinte à " + propertyPath);
        }
        
        context.incrementDepth();
        
        try {
            for (String propertyName : dto.getPropertyNames()) {
                String currentPath = buildPropertyPath(propertyPath, propertyName);
                
                if (isTooltipProperty(propertyName)) {
                    SMTValidationCapability capability = checkTooltipForValidationCapability(
                        dto, 
                        propertyName, 
                        currentPath);
                    
                    if (!capability.canValidate()) {
                        return capability;
                    }
                } else if (isNestedDto(dto, propertyName)) {
                    GwtAnnotatedDto nestedDto = dto.getPropertyValue(propertyName);
                    SMTValidationCapability capability = checkCanValidateSMTRecursive(
                        nestedDto, 
                        context, 
                        currentPath);
                    
                    if (!capability.canValidate()) {
                        return capability;
                    }
                }
            }
            
            return SMTValidationCapability.yes();
            
        } finally {
            context.decrementDepth();
        }
    }
    
    /**
     * Vérifie si un tooltip empêche la validation (utilisateur est créateur SER)
     */
    private static SMTValidationCapability checkTooltipForValidationCapability(
            GwtAnnotatedDto dto, 
            String tooltipProperty,
            String propertyPath) {
        
        SMTOutput tooltip = dto.getPropertyValue(tooltipProperty);
        
        if (tooltip == null) {
            return SMTValidationCapability.yes();
        }
        
        // Pas d'utilisateur SMT = pas de restriction
        if (tooltip.getUtilisateurSMT() == null) {
            return SMTValidationCapability.yes();
        }
        
        // Vérifier si c'est un SER et si l'utilisateur courant est le créateur
        if (tooltip.getIsSER() != null && tooltip.getIsSER()) {
            String currentUser = ArtContext.getInstance().getUniqueMatricule();
            String serUser = tooltip.getUtilisateurSer();
            
            if (serUser != null && serUser.equalsIgnoreCase(currentUser)) {
                return SMTValidationCapability.no(
                    String.format("L'utilisateur %s est le créateur SER du SMT %s", 
                        currentUser, propertyPath));
            }
        }
        
        return SMTValidationCapability.yes();
    }
    
    // ==================== Méthodes utilitaires ====================
    
    private static boolean isValidationProperty(String propertyName) {
        return propertyName != null && propertyName.endsWith(VALIDATION_SUFFIX);
    }
    
    private static boolean isTooltipProperty(String propertyName) {
        return propertyName != null && propertyName.endsWith(TOOLTIP_SUFFIX);
    }
    
    private static boolean isNestedDto(GwtAnnotatedDto dto, String propertyName) {
        if (propertyName == null) {
            return false;
        }
        
        Object value = dto.getPropertyValue(propertyName);
        return value instanceof GwtAnnotatedDto;
    }
    
    private static String buildPropertyPath(String parentPath, String propertyName) {
        if (parentPath == null || parentPath.isEmpty()) {
            return propertyName;
        }
        return parentPath + "." + propertyName;
    }
}
