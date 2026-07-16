package lu.bgl.services.customerrisk.impl;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import org.dozer.DozerBeanMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import lu.bgl.creditcontract.api.CreditContractService;
import lu.bgl.customer.risk.api.bean.AuthorizedOverdraft;
import lu.bgl.nomenclature.api.NomenclatureService;
import lu.bgl.services.customerrisk.impl.dto.AuthorizedOverdraftDto;
import lu.bgl.services.customerrisk.impl.facade.MyBatisServiceFacade;
import lu.bgl.services.customerrisk.impl.helper.CustomerRiskHelper;
import lu.bgl.thirdparty.api.ThirdPartyService;

@ExtendWith(MockitoExtension.class)
class CustomerRiskServiceExporterTest {

    @Mock
    private MyBatisServiceFacade myBatisServiceFacade;

    @Mock
    private DozerBeanMapper dozerBeanMapper;

    @Mock
    private NomenclatureService nomenclatureService;

    @Mock
    private CreditContractService creditContractService;

    @Mock
    private CustomerRiskHelper customerRiskHelper;

    @Mock
    private ThirdPartyService thirdPartyService;

    @InjectMocks
    private CustomerRiskServiceExporter customerRiskServiceExporter;

    private static final String CONTRACT_REFERENCE = "30-12345-01";

    @BeforeEach
    void setUp() {
        customerRiskServiceExporter = new CustomerRiskServiceExporter(
                myBatisServiceFacade, dozerBeanMapper, nomenclatureService,
                creditContractService, customerRiskHelper, thirdPartyService);
    }

    @Test
    void listAuthorizedOverdrafts_shouldThrowIllegalArgumentException_whenReferenceIsNull() {
        assertThatThrownBy(() -> customerRiskServiceExporter.listAuthorizedOverdrafts(null))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessage("Missing parameters");

        verifyNoInteractions(myBatisServiceFacade);
    }

    @Test
    void listAuthorizedOverdrafts_shouldThrowIllegalArgumentException_whenReferenceIsEmpty() {
        assertThatThrownBy(() -> customerRiskServiceExporter.listAuthorizedOverdrafts("   "))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessage("Missing parameters");

        verifyNoInteractions(myBatisServiceFacade);
    }

    @Test
    void listAuthorizedOverdrafts_shouldReturnEmptyList_whenNoOverdraftFound() throws Exception {
        when(myBatisServiceFacade.getAuthorizedOverdraftsByContractReference(CONTRACT_REFERENCE))
                .thenReturn(Collections.emptyList());

        List<AuthorizedOverdraft> result = customerRiskServiceExporter.listAuthorizedOverdrafts(CONTRACT_REFERENCE);

        assertThat(result).isEmpty();
        verifyNoInteractions(dozerBeanMapper);
    }

    @Test
    void listAuthorizedOverdrafts_shouldReturnEmptyList_whenFacadeReturnsNull() throws Exception {
        when(myBatisServiceFacade.getAuthorizedOverdraftsByContractReference(CONTRACT_REFERENCE))
                .thenReturn(null);

        List<AuthorizedOverdraft> result = customerRiskServiceExporter.listAuthorizedOverdrafts(CONTRACT_REFERENCE);

        assertThat(result).isEmpty();
        verifyNoInteractions(dozerBeanMapper);
    }

    @Test
    void listAuthorizedOverdrafts_shouldReturnMappedList_whenOverdraftsFound() throws Exception {
        AuthorizedOverdraftDto dto1 = buildDto(CONTRACT_REFERENCE, BigDecimal.valueOf(1000, 2), "Autre");
        AuthorizedOverdraftDto dto2 = buildDto(CONTRACT_REFERENCE, BigDecimal.valueOf(250000, 2), "Reprise");

        when(myBatisServiceFacade.getAuthorizedOverdraftsByContractReference(CONTRACT_REFERENCE))
                .thenReturn(Arrays.asList(dto1, dto2));

        AuthorizedOverdraft bean1 = new AuthorizedOverdraft();
        bean1.setContractReference(CONTRACT_REFERENCE);
        AuthorizedOverdraft bean2 = new AuthorizedOverdraft();
        bean2.setContractReference(CONTRACT_REFERENCE);

        when(dozerBeanMapper.map(dto1, AuthorizedOverdraft.class)).thenReturn(bean1);
        when(dozerBeanMapper.map(dto2, AuthorizedOverdraft.class)).thenReturn(bean2);

        List<AuthorizedOverdraft> result = customerRiskServiceExporter.listAuthorizedOverdrafts(CONTRACT_REFERENCE);

        assertThat(result).hasSize(2).containsExactly(bean1, bean2);
        verify(dozerBeanMapper).map(dto1, AuthorizedOverdraft.class);
        verify(dozerBeanMapper).map(dto2, AuthorizedOverdraft.class);
    }

    @Test
    void listAuthorizedOverdrafts_shouldFilterOutNullDtos() throws Exception {
        AuthorizedOverdraftDto dto = buildDto(CONTRACT_REFERENCE, BigDecimal.TEN, "Autre");

        when(myBatisServiceFacade.getAuthorizedOverdraftsByContractReference(CONTRACT_REFERENCE))
                .thenReturn(Arrays.asList(dto, null));

        AuthorizedOverdraft bean = new AuthorizedOverdraft();
        when(dozerBeanMapper.map(dto, AuthorizedOverdraft.class)).thenReturn(bean);

        List<AuthorizedOverdraft> result = customerRiskServiceExporter.listAuthorizedOverdrafts(CONTRACT_REFERENCE);

        assertThat(result).hasSize(1).containsExactly(bean);
    }

    @Test
    void listAuthorizedOverdrafts_shouldCallFacadeWithTrimmedOrExactReference() throws Exception {
        when(myBatisServiceFacade.getAuthorizedOverdraftsByContractReference(anyString()))
                .thenReturn(Collections.emptyList());

        customerRiskServiceExporter.listAuthorizedOverdrafts(CONTRACT_REFERENCE);

        verify(myBatisServiceFacade).getAuthorizedOverdraftsByContractReference(CONTRACT_REFERENCE);
    }

    private AuthorizedOverdraftDto buildDto(final String contractReference, final BigDecimal amount, final String reasonLabel) {
        AuthorizedOverdraftDto dto = new AuthorizedOverdraftDto();
        dto.setContractReference(contractReference);
        dto.setBeginDate(LocalDate.now().minusDays(10));
        dto.setEndDate(LocalDate.now().plusDays(20));
        dto.setAmount(amount);
        dto.setReasonLabel(reasonLabel);
        return dto;
    }
}
