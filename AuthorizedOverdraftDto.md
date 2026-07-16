package lu.bgl.services.customerrisk.impl.dto;

import java.io.Serializable;
import java.math.BigDecimal;
import java.time.LocalDate;

public class AuthorizedOverdraftDto implements Serializable {

    private static final long serialVersionUID = 1L;

    private String contractReference;
    private LocalDate beginDate;
    private LocalDate endDate;
    private LocalDate cancellationDate;
    private BigDecimal amount;
    private String reasonLabel;

    public String getContractReference() { return contractReference; }
    public void setContractReference(final String contractReference) { this.contractReference = contractReference; }

    public LocalDate getBeginDate() { return beginDate; }
    public void setBeginDate(final LocalDate beginDate) { this.beginDate = beginDate; }

    public LocalDate getEndDate() { return endDate; }
    public void setEndDate(final LocalDate endDate) { this.endDate = endDate; }

    public LocalDate getCancellationDate() { return cancellationDate; }
    public void setCancellationDate(final LocalDate cancellationDate) { this.cancellationDate = cancellationDate; }

    public BigDecimal getAmount() { return amount; }
    public void setAmount(final BigDecimal amount) { this.amount = amount; }

    public String getReasonLabel() { return reasonLabel; }
    public void setReasonLabel(final String reasonLabel) { this.reasonLabel = reasonLabel; }
}
