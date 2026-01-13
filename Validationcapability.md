package lu.bgl.art.main.client.helper.smt;

/**
 * Résultat de la vérification de capacité de validation.
 * Compatible Java 7.
 */
public class SMTValidationCapability {
    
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
    
    @Override
    public String toString() {
        if (canValidate) {
            return "SMTValidationCapability{canValidate=true}";
        }
        return "SMTValidationCapability{canValidate=false, reason='" + reason + "'}";
    }
}
