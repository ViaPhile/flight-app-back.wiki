package lu.bgl.art.main.client.helper.smt;

/**
 * Résultat de la vérification de validation SMT.
 * Compatible Java 7.
 */
public class SMTValidationResult {
    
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
    
    @Override
    public String toString() {
        if (allValidated) {
            return "SMTValidationResult{allValidated=true}";
        }
        return "SMTValidationResult{allValidated=false, reason='" + reason + 
               "', firstInvalidProperty='" + firstInvalidProperty + "'}";
    }
}
