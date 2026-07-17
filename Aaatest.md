package lu.bgl.services.customerrisk.impl;

import static java.util.Comparator.comparing;
import static lu.bgl.lib.utils8.lang.dn.RdnKeyword.E;
import static org.junit.jupiter.api.Assertions.assertDoesNotThrow;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.ArgumentMatchers.contains;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.never;

import java.io.IOException;
import java.math.BigDecimal;
import java.security.GeneralSecurityException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Collections;
import java.util.List;
import java.util.function.BinaryOperator;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.Stream;

import org.dozer.DozerBeanMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.MethodSource;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Mockito;

import lu.bgl.creditcontract.api.CreditContractService;
import lu.bgl.customer.risk.api.CustomerRiskService;
import lu.bgl.customer.risk.api.bean.BusinessGroup;
import lu.bgl.customer.risk.api.bean.BusinessGroupLink;
import lu.bgl.customer.risk.api.bean.BusinessGroupSearchCriteria;
import lu.bgl.customer.risk.api.bean.CodeLabelResult;
import lu.bgl.customer.risk.api.bean.CustomerGroupRMPMInformations;
import lu.bgl.customer.risk.api.bean.CustomerHistoricalDefault;
import lu.bgl.customer.risk.api.bean.CustomerRatings;
import lu.bgl.customer.risk.api.bean.CustomerRiskInformations;
import lu.bgl.customer.risk.api.bean.CustomerRiskLocalRMPMInformations;
import lu.bgl.customer.risk.api.bean.Editus;
import lu.bgl.customer.risk.api.bean.EditusForUpdate;
import lu.bgl.customer.risk.api.bean.Loo;
import lu.bgl.customer.risk.api.bean.LooSearchInput;
import lu.bgl.customer.risk.api.bean.RCSL;
import lu.bgl.customer.risk.api.bean.Rating;
import lu.bgl.customer.risk.api.bean.RatingModel;
import lu.bgl.customer.risk.api.bean.ThirdParty;
import lu.bgl.customer.risk.api.bean.editus.Company;
import lu.bgl.customer.risk.api.bean.editus.Data;
import lu.bgl.customer.risk.api.bean.editus.Data.StatusEnum;
import lu.bgl.customer.risk.api.bean.editus.DocumentTypeEnum;
import lu.bgl.fwk.jef.tests.assertj.JefAssertionHelper;
import lu.bgl.nomenclature.api.NomenclatureService;
import lu.bgl.services.customerrisk.impl.dto.CurrencyDataDto;
import lu.bgl.services.customerrisk.impl.dto.DevDto;
import lu.bgl.services.customerrisk.impl.dto.EditusFinancialBalanceDto;
import lu.bgl.services.customerrisk.impl.dto.EditusFinancialDataDto;
import lu.bgl.services.customerrisk.impl.dto.EditusFinancialResultDto;
import lu.bgl.services.customerrisk.impl.facade.MyBatisServiceFacade;
import lu.bgl.services.customerrisk.impl.helper.CustomerRiskCompareModificationHelper;
import lu.bgl.services.customerrisk.impl.helper.CustomerRiskHelper;
import lu.bgl.services.customerrisk.impl.helper.DtoInitializationHelper;
import lu.bgl.services.customerrisk.impl.helper.EditusListAmount;
import lu.bgl.services.datahubext.ihub.api.company.consultation.CompanyDataConsultationService;
import lu.bgl.services.datahubext.ihub.api.company.consultation.DheDonneeTiersIhub;
import lu.bgl.services.email.api.EmailService;
import lu.bgl.thirdparty.api.ThirdPartyService;
import lu.fwk.rsa.service.api.RsaFaultException;

/**
 * NOTE: refactored to remove duplicated fixture-building code. Behavior/assertions
 * are kept identical to the original test suite; only structure was extracted.
 * Since the CustomerRiskServiceExporter/CustomerRiskHelper source wasn't available
 * during this refactor, all original method calls and signatures were preserved as-is.
 */
public class CustomerRiskServiceExporterTest extends CustomerRiskServiceMock {

    public static final String FORF = "FORF";
    public static final String AAA = "AAA";
    private static final String AMORF = "AMORF";
    private static final String RFCPTPER = "018C30g0hxisupRm";
    private static final Integer NOIDTTIEI = 10408862;
    private static final Integer NOIDTTIEM = 10230668;
    private static final String INTEGRATED_AT = "2016-12-30T23:27:02.759Z";

    private DozerBeanMapper dozerBeanMapper;

    @Mock
    private MyBatisServiceFacade myBatisServiceFacade;

    @Mock
    private NomenclatureService nomenclatureService;

    @Mock
    private CreditContractService creditContractService;

    @Mock
    private CompanyDataConsultationService companyDataConsultationService;

    @Mock
    private EmailService emailService;

    @Mock
    private ThirdPartyService thirdPartyService;

    @Mock
    private CustomerRiskService customerRiskService;

    @Mock
    private CustomerRiskCompareModificationHelper customerRiskCompareModificationHelper;

    @Mock
    private CustomerRiskHelper customerRiskHelper;

    @InjectMocks
    private CustomerRiskServiceExporter customerRiskServiceExporter;

    @BeforeEach
    void setUp() throws RsaFaultException {

        myBatisServiceFacade = mock(MyBatisServiceFacade.class);
        nomenclatureService = mock(NomenclatureService.class);
        creditContractService = mock(CreditContractService.class);
        companyDataConsultationService = mock(CompanyDataConsultationService.class);
        emailService = mock(EmailService.class);
        customerRiskService = mock(CustomerRiskService.class);
        dozerBeanMapper = new DozerBeanMapper();
        dozerBeanMapper.setMappingFiles(List.of("dozer-mapping.xml"));
        customerRiskHelper = mock(CustomerRiskHelper.class);
        thirdPartyService = mock(ThirdPartyService.class);

        DheDonneeTiersIhub dheDonneeTiersIhub = new DheDonneeTiersIhub();
        dheDonneeTiersIhub.setCategoryDataCode(FORF);

        List<EditusListAmount> editusFinancialAccounts = new ArrayList<>();
        EditusListAmount ela = new EditusListAmount(new BigDecimal(10), Arrays.asList("MT_AUR_CRA_LNG_TER", "MT_AUR_RPL", "MT_DTE_LNG_TER_AEE", "MT_DTE_CRS_TER_FIN",
                "MT_PVS_ABR_TER", "MT_FDS_PRS", "MT_CRA_LNG_TER", "MT_CRA_ABR_TER", "MT_DTE_LNG_TER", "MT_DTE_ABR_TER", "MT_DTE_LNG_TER_COM", "MT_DTE_CRS_TER_SOC",
                "MT_AUR_DTE_CRS_TER", "MT_CRA_ETP_ABR_TER", "MT_CRA_ETP_LNG_TER", "MT_EPT_LNG_TER", "MT_ACT_IMM", "MT_ACT_CIR", "MT_PSF_FDS_PRS"));
        editusFinancialAccounts.add(ela);

        CurrencyDataDto currencyDataDto = new CurrencyDataDto();
        currencyDataDto.setBuyerRate(new BigDecimal("1.5"));
        currencyDataDto.setSellerRate(new BigDecimal("1.6"));

        EditusFinancialBalanceDto editusFinancialBalanceDto = DtoInitializationHelper.initialize(10230668, "", "", "", "2016-12-30T23:27:02.759", "", "", INTEGRATED_AT,
                editusFinancialAccounts, "RCS", currencyDataDto);

        EditusFinancialDataDto editusFinancialDataDto = new EditusFinancialDataDto();
        editusFinancialDataDto.setPeriodicAccountReference("period");
        editusFinancialDataDto.setAccountStatementDate("2020/12/29");
        editusFinancialDataDto.setCodeOrigineSaisie("aaa");
        editusFinancialDataDto.setPerimetreDonneesFinanciaires("aaa");
        editusFinancialDataDto.setCodeDeviseCompte("EUR");
        editusFinancialDataDto.setMontantCapilatSocial(new BigDecimal(10));
        editusFinancialDataDto.setBooleanValidation('1');

        EditusFinancialResultDto editusFinancialResultDto = new EditusFinancialResultDto();
        editusFinancialResultDto.setReferenceComptePeriodique("ref");
        editusFinancialResultDto.setDateArreteCompte("2020/12/19");

        Mockito.when(this.myBatisServiceFacade.getLastFinancialForEditusData(Mockito.any())).thenReturn(editusFinancialDataDto);
        Mockito.when(this.myBatisServiceFacade.getLastFinancialBalanceForEditus(Mockito.any())).thenReturn(editusFinancialBalanceDto);
        Mockito.when(this.myBatisServiceFacade.getLastFinancialResultForEditus(Mockito.any())).thenReturn(editusFinancialResultDto);

        Mockito.when(this.myBatisServiceFacade.getThirdPartyInformations(Mockito.any())).thenReturn(getThirdPartyInformations(REIR));
        Mockito.when(this.myBatisServiceFacade.getThirdPartyRiskInformations(Mockito.any())).thenReturn(getThirdPartyRiskInformations("P"));
        Mockito.when(this.myBatisServiceFacade.getThirdPartyGRRRiskInformations(Mockito.any())).thenReturn(getThirdPartyGRRRiskInformations());
        Mockito.when(this.myBatisServiceFacade.getPreviousIGRDefaultSituation(Mockito.any())).thenReturn("GRC");
        Mockito.when(this.myBatisServiceFacade.getRatingModels()).thenReturn(getRatingModels());
        Mockito.when(this.myBatisServiceFacade.getDaysNumberWithoutMandatoryTriggerAndDefaultsTriggers(Mockito.any())).thenReturn(getDaysNumberWithoutMandatoryTriggerAndDefaultsTriggers());
        Mockito.when(this.myBatisServiceFacade.getBeginDateLastEDXDefaultSituation(Mockito.any())).thenReturn(getBeginDateLastEDXDefaultSituation());
        Mockito.when(this.myBatisServiceFacade.getEndDateLastEDXDefaultSituation(Mockito.any())).thenReturn(getEndDateLastEDXDefaultSituation());
        Mockito.when(this.myBatisServiceFacade.getBeginDateLastCERDefaultSituation(Mockito.any())).thenReturn(getBeginDateLastCERDefaultSituation());
        Mockito.when(this.myBatisServiceFacade.getEndDateLastCERDefaultSituation(Mockito.any())).thenReturn(getEndDateLastCERDefaultSituation());
        Mockito.when(this.myBatisServiceFacade.getCustomerRatings(Mockito.any())).thenReturn(getCustomerRatings());
        Mockito.when(this.myBatisServiceFacade.getBusinessGroup(Mockito.any())).thenReturn(getBusinessGroup());
        Mockito.when(this.myBatisServiceFacade.getBusinessGroupLinks(Mockito.any())).thenReturn(getBusinessGroupLinks());
        Mockito.when(this.myBatisServiceFacade.getLeasingForLoo(Mockito.any())).thenReturn(getLeasingForLoo());
        Mockito.when(this.nomenclatureService.getCurrencies()).thenReturn(getCurrencyList());
        Mockito.when(this.creditContractService.getContractsByPrimaryContractForLoo(Mockito.any())).thenReturn(getContractsByPrimaryContractForLoo());
        Mockito.when(this.myBatisServiceFacade.getContractLoo(Mockito.any())).thenReturn(getContractLoo());
        Mockito.when(this.myBatisServiceFacade.getThirdPartyInformations(Mockito.any())).thenReturn(getThirdPartyInformations());
        Mockito.when(this.myBatisServiceFacade.getCountryOfBusiness(Mockito.any())).thenReturn(getCountryOfBusiness());
        Mockito.when(this.myBatisServiceFacade.getCountryPrincipalActivity(Mockito.any())).thenReturn(getCountryOfBusiness());
        Mockito.when(this.myBatisServiceFacade.getRMPMCustomerRating(Mockito.any())).thenReturn(getRMPMCustomerRating());
        Mockito.when(this.myBatisServiceFacade.getRMPMCustomerPooling(Mockito.any())).thenReturn(getRMPMCustomerRating());
        Mockito.when(this.myBatisServiceFacade.getRMPMGRRUnsecured(Mockito.any())).thenReturn(getRMPMGRRUnsecured());
        Mockito.when(this.myBatisServiceFacade.getThirdPartyRatingCreditData(Mockito.any())).thenReturn(getThirdPartyRatingCreditData());
        Mockito.when(this.myBatisServiceFacade.getThirdPartyRiskCreditData(Mockito.any())).thenReturn(getThirdPartyRiskCreditData());
        Mockito.when(this.myBatisServiceFacade.getLastDefaultSituation(Mockito.any())).thenReturn(getLastDefaultSituation());
        Mockito.when(this.myBatisServiceFacade.getExternalRatingBaloise(Mockito.any())).thenReturn(getExternalRatingBaloise());
        Mockito.when(this.myBatisServiceFacade.getThirdPartyLocalInformations(Mockito.any())).thenReturn(getThirdPartyLocalInformations());
        Mockito.when(this.myBatisServiceFacade.getLastFinancialData(Mockito.any())).thenReturn(getLastFinancialData());
        Mockito.when(this.myBatisServiceFacade.getRMPMCustomerRatingFORFandAMORF(Mockito.any())).thenReturn(getRMPMCustomerRatingFORFandAMORF());
        Mockito.when(this.myBatisServiceFacade.getSmallestValidDateForRedNotation(Mockito.any())).thenReturn(getSmallestValidDateForRedNotation());
        Mockito.when(this.myBatisServiceFacade.getMostRecentValidDateForRedNotation(Mockito.any())).thenReturn(getMostRecentValidDateForRedNotation());
        Mockito.when(this.myBatisServiceFacade.getAmountActifSocial(Mockito.any())).thenReturn(getAmountActifSocial());
        Mockito.when(this.myBatisServiceFacade.getSocialTurnOverFromRADOB(Mockito.any())).thenReturn(getSocialTurnOverFromRADOB());
        Mockito.when(this.myBatisServiceFacade.getSocialTurnOver(Mockito.any())).thenReturn(getSocialTurnOverFromRADOB());
        Mockito.when(this.myBatisServiceFacade.getConsolatedTurnOver(Mockito.any())).thenReturn(getSocialTurnOverFromRADOB());
        Mockito.when(this.myBatisServiceFacade.getThirdPartyGroupRMPMInformations(Mockito.any())).thenReturn(getThirdPartyGroupRMPMInformations());
        Mockito.when(this.myBatisServiceFacade.listClienteleLinesGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listEntitiesGestRMPMGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listTypologyCodesGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listClienteleTypes()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listMutualizedClassTypesGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listRatingModelsGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listReglementaryCategoryGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listBusinessLineTypes()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listEventNPE()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.listEventNPEGroup()).thenReturn(codeLabelResultList());
        Mockito.when(this.myBatisServiceFacade.getBusinessGroupById(Mockito.any())).thenReturn(getBusinessGroupById());
        Mockito.when(this.myBatisServiceFacade.getBusinessGroupList(Mockito.any())).thenReturn(getBusinessGroupList());
        Mockito.when(this.myBatisServiceFacade.getExchangeRate(Mockito.any())).thenReturn(getExchangeRate());
        Mockito.when(this.companyDataConsultationService.getInfoCompagnyByRCSLAndCategoryDataCode(Mockito.any())).thenReturn(dheDonneeTiersIhub);

        customerRiskCompareModificationHelper = new CustomerRiskCompareModificationHelper(myBatisServiceFacade, emailService);

        customerRiskServiceExporter = new CustomerRiskServiceExporter(myBatisServiceFacade, dozerBeanMapper, nomenclatureService, creditContractService, customerRiskHelper, thirdPartyService);
    }

    // ---------------------------------------------------------------------
    // Fixture / builder helpers (extracted to remove duplication)
    // ---------------------------------------------------------------------

    private CustomerRiskServiceExporter buildExporterWithHelper(CustomerRiskHelper helper) {
        return new CustomerRiskServiceExporter(myBatisServiceFacade, dozerBeanMapper, nomenclatureService, creditContractService, helper, thirdPartyService);
    }

    private CustomerRiskHelper newCustomerRiskHelper() {
        return new CustomerRiskHelper(myBatisServiceFacade, companyDataConsultationService, dozerBeanMapper, customerRiskCompareModificationHelper);
    }

    private ThirdParty thirdPartyWithId(int id) {
        ThirdParty thirdParty = new ThirdParty();
        thirdParty.setId(id);
        return thirdParty;
    }

    private static Data dataOf(String key, String value) {
        Data data = new Data();
        data.setKey(key);
        data.setValue(value);
        data.setStatus(StatusEnum.AVAILABLE);
        return data;
    }

    /** Builds an Editus/Company/Data structure shared by most FINANCIAL_DOC_* tests. */
    private Editus buildFinancialEditus(int thirdPartyId, String docType, String scope, String devise, List<Data> accounts) {
        Editus editus = new Editus();
        Company company = new Company();
        company.setIntegratedAt(INTEGRATED_AT);
        company.setDocumentType(DocumentTypeEnum.FINANCIAL);
        editus.setCompanyEditus(company);

        List<Data> amounts = new ArrayList<>();
        amounts.add(dataOf("FINANCIAL_DOC_TYPE", docType));
        amounts.add(dataOf("FINANCIAL_DOC_SCOPE", scope));
        amounts.add(dataOf("FINANCIAL_DOC_DATE", "2017-07-03T22:00:00Z"));
        amounts.add(dataOf("FINANCIAL_DOC_YEAR_START", "2016-09-30T23:00:00Z"));
        amounts.add(dataOf("FINANCIAL_DOC_YEAR_END", "2016-12-30T23:00:00Z"));
        amounts.add(dataOf("FINANCIAL_DOC_DEVISE", devise));

        Data accountsData = new Data();
        accountsData.setKey("FINANCIAL_DOC_ACCOUNTS");
        accountsData.setValues(accounts);
        accountsData.setStatus(StatusEnum.AVAILABLE);
        amounts.add(accountsData);

        editus.getCompanyEditus().setData(amounts);
        editus.setIdThirdParty(thirdPartyId);
        return editus;
    }

    /** Variant used by operationSurTable tests: no documentType, empty source. */
    private Editus buildEditusForOperationSurTable(String devise) {
        Editus editus = new Editus();
        Company company = new Company();
        company.setIntegratedAt(INTEGRATED_AT);
        company.setSource("");
        editus.setCompanyEditus(company);

        List<Data> amounts = new ArrayList<>();
        amounts.add(dataOf("FINANCIAL_DOC_TYPE", "B"));
        amounts.add(dataOf("FINANCIAL_DOC_SCOPE", "CONSOLIDE"));
        amounts.add(dataOf("FINANCIAL_DOC_DATE", "2017-07-03T22:00:00Z"));
        amounts.add(dataOf("FINANCIAL_DOC_YEAR_START", "2016-09-30T23:00:00Z"));
        amounts.add(dataOf("FINANCIAL_DOC_YEAR_END", "2016-12-30T23:00:00Z"));
        amounts.add(dataOf("FINANCIAL_DOC_DEVISE", devise));

        Data accountsData = new Data();
        accountsData.setKey("FINANCIAL_DOC_ACCOUNTS");
        accountsData.setValues(majMontant());
        accountsData.setStatus(StatusEnum.AVAILABLE);
        amounts.add(accountsData);

        editus.getCompanyEditus().setData(amounts);
        editus.setIdThirdParty(10441658);
        return editus;
    }

    private void assertCodeLabelResultListOfSizeTwo(List<CodeLabelResult> list) {
        JefAssertionHelper.assertNotNull(list);
        JefAssertionHelper.assertEquals(2, list.size());
    }

    // ---------------------------------------------------------------------
    // Tests
    // ---------------------------------------------------------------------

    @Test
    public void testGetCustomerRiskInfomrations() throws RsaFaultException {
        ThirdParty thirdParty = thirdPartyWithId(ID_TIERS);

        CustomerRiskInformations customerRiskInformations = customerRiskServiceExporter.getCustomerRiskInformations(thirdParty);

        JefAssertionHelper.assertNotNull(customerRiskInformations);
        JefAssertionHelper.assertEquals(thirdParty.getId(), customerRiskInformations.getId());
    }

    @Test
    public void testGetRatingModels() throws RsaFaultException {
        List<RatingModel> ratingModelList = customerRiskServiceExporter.getRatingModels();

        JefAssertionHelper.assertNotNull(ratingModelList);
        JefAssertionHelper.assertFalse(ratingModelList.isEmpty());
    }

    @Test
    public void testGetCustomerHistoricalDefault() throws RsaFaultException {
        ThirdParty thirdParty = thirdPartyWithId(ID_TIERS);

        CustomerHistoricalDefault customerHistoricalDefault = customerRiskServiceExporter.getCustomerHistoricalDefault(thirdParty);

        JefAssertionHelper.assertNotNull(customerHistoricalDefault);
    }

    @Test
    public void testGetCustomerRatings_SOV() throws RsaFaultException {
        Mockito.when(this.myBatisServiceFacade.getThirdPartyInformations(Mockito.any())).thenReturn(getThirdPartyInformations(SOV));
        Mockito.when(this.myBatisServiceFacade.getCustomerRatings(Mockito.any())).thenReturn(getCustomerRatings());

        CustomerRiskServiceExporter localExporter = buildExporterWithHelper(newCustomerRiskHelper());
        CustomerRatings customerRatings = localExporter.getCustomerRatings(thirdPartyWithId(ID_TIERS));

        JefAssertionHelper.assertFalse(customerRatings.getRatings().isEmpty());
    }

    /**
     * Replaces the 6 near-identical testGetCustomerPoolingCaseOne..Six tests,
     * which only varied by risk status and pooling amount.
     */
    @ParameterizedTest(name = "riskStatus={0}, poolingAmount={1}")
    @MethodSource("customerPoolingScenarios")
    void testGetCustomerRatings_customerPoolingScenarios(String riskStatus, BigDecimal poolingAmount) throws RsaFaultException {
        Mockito.when(this.myBatisServiceFacade.getThirdPartyInformations(Mockito.any())).thenReturn(getThirdPartyInformations(REIR));
        Mockito.when(this.myBatisServiceFacade.getThirdPartyRiskInformations(Mockito.any())).thenReturn(getThirdPartyRiskInformations(riskStatus));
        Mockito.when(this.myBatisServiceFacade.getCustomerPooling(Mockito.any())).thenReturn(getCustomerPooling(poolingAmount));
        Mockito.when(this.myBatisServiceFacade.getCustomerRatings(Mockito.any())).thenReturn(getCustomerRatings());

        CustomerRiskServiceExporter localExporter = buildExporterWithHelper(newCustomerRiskHelper());
        CustomerRatings customerRatings = localExporter.getCustomerRatings(thirdPartyWithId(ID_TIERS));

        JefAssertionHelper.assertFalse(customerRatings.getRatings().isEmpty());
    }

    private static Stream<Arguments> customerPoolingScenarios() {
        return Stream.of(
                Arguments.of("P", BigDecimal.valueOf(0.05)),
                Arguments.of("P", null),
                Arguments.of("P", BigDecimal.valueOf(50.00)),
                Arguments.of("P", BigDecimal.valueOf(100.00)),
                Arguments.of("D", BigDecimal.valueOf(100.00)),
                Arguments.of("U", BigDecimal.valueOf(100.00)));
    }

    @Test
    public void testGetBusinessGroup() throws RsaFaultException {
        ThirdParty thirdParty = thirdPartyWithId(ID_TIERS);

        BusinessGroup businessGroup = customerRiskServiceExporter.getBusinessGroup(thirdParty);

        JefAssertionHelper.assertNotNull(businessGroup);
        JefAssertionHelper.assertEquals(ID_BUSINESS_GROUP, businessGroup.getId());
    }

    @Test
    public void testListBusinessGroupLink() throws RsaFaultException {
        BusinessGroup businessGroup = new BusinessGroup();
        businessGroup.setId(ID_BUSINESS_GROUP);

        List<BusinessGroupLink> businessGroupLinkList = customerRiskServiceExporter.listBusinessGroupLink(businessGroup);

        JefAssertionHelper.assertNotNull(businessGroupLinkList);
        JefAssertionHelper.assertFalse(businessGroupLinkList.isEmpty());
    }

    @Test
    public void testGetLoo() throws RsaFaultException {
        LooSearchInput input = new LooSearchInput();
        input.setPrimaryContractList(List.of("444444", "111"));

        List<Loo> looList = customerRiskServiceExporter.getLoo(input);

        JefAssertionHelper.assertNotNull(looList);
        JefAssertionHelper.assertFalse(looList.isEmpty());
    }

    @Test
    public void testGetCustomerRiskLocalRMPMInformations() throws RsaFaultException {
        ThirdParty thirdParty = thirdPartyWithId(THIRD_PARTY_ID);

        CustomerRiskLocalRMPMInformations localRMPMInformations = customerRiskServiceExporter.getCustomerRiskLocalRMPMInformations(thirdParty);

        JefAssertionHelper.assertNotNull(localRMPMInformations);
    }

    @Test
    public void testGetCustomerGroupRMPMInformations() throws RsaFaultException {
        ThirdParty thirdParty = thirdPartyWithId(ID_TIERS);

        CustomerGroupRMPMInformations customerGroupRMPMInformations = customerRiskServiceExporter.getCustomerGroupRMPMInformations(thirdParty);

        JefAssertionHelper.assertNotNull(customerGroupRMPMInformations);
        JefAssertionHelper.assertEquals(ID_TIERS, customerGroupRMPMInformations.getId());
    }

    @Test
    public void testGetListOfCodeLabelResult() throws RsaFaultException {
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listClienteleLinesGroup());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listEntitiesGestRMPMGroup());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listTypologyCodesGroup());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listClienteleTypes());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listMutualizedClassTypesGroup());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listRatingModelsGroup());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listReglementaryCategoryGroup());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listBusinessLineTypes());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listEventNPE());
        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listEventNPEGroup());
    }

    @Test
    void testSearchBusinessGroup() throws RsaFaultException {
        BusinessGroupSearchCriteria searchCriteria = new BusinessGroupSearchCriteria();
        searchCriteria.setId(ID_BUSINESS_GROUP);

        BusinessGroup businessGroup = customerRiskServiceExporter.searchBusinessGroup(searchCriteria);

        JefAssertionHelper.assertNotNull(businessGroup);
        JefAssertionHelper.assertEquals(ID_BUSINESS_GROUP, businessGroup.getId());
    }

    @Test
    public void testGetBusinessGroupList() throws RsaFaultException {
        ThirdParty thirdParty = thirdPartyWithId(ID_TIERS);

        List<BusinessGroup> businessGroupList = customerRiskServiceExporter.getBusinessGroupList(thirdParty);

        JefAssertionHelper.assertNotNull(businessGroupList);
        JefAssertionHelper.assertFalse(businessGroupList.isEmpty());
    }

    @Test
    public void testLambdaExpressionGetDateMaxForDistinctType() {
        List<Rating> ratingList = new ArrayList<>();

        ratingList.add(ratingOf(AMORF, 100));
        ratingList.add(ratingOf(FORF, 70));
        ratingList.add(ratingOf(AMORF, 80));
        ratingList.add(ratingOf(FORF, 60));
        ratingList.add(ratingOf(FORF, 50));
        ratingList.add(ratingOf(AMORF, 40));
        ratingList.add(ratingOf(FORF, 200));
        ratingList.add(ratingOf(AAA, 200));

        // une collection qui contient des Ratings avec des dates de fin de validité maximal pour chaque type
        Collection<Rating> ratingCollection = ratingList.stream()
                .collect(Collectors.toMap(Rating::getType, Function.identity(), BinaryOperator.maxBy(comparing(Rating::getEndDate))))
                .values();

        List<Rating> listFinal = new ArrayList<>(ratingCollection);
        JefAssertionHelper.assertEquals(3, listFinal.size());
    }

    private Rating ratingOf(String type, long endDateOffsetDays) {
        Rating rating = new Rating();
        rating.setType(type);
        rating.setEndDate(LocalDate.now().plusDays(endDateOffsetDays));
        return rating;
    }

    @Test
    public void testInitialize() {
        List<EditusListAmount> editusFinancialAccounts1 = new ArrayList<>();
        editusFinancialAccounts1.add(new EditusListAmount(new BigDecimal(10), Arrays.asList("MT_PRD_FIN", "MT_RSL_FIN", "MT_CHA_FIN", "MT_IPT", "MT_COR_VAL_FIN", "MT_IPT_RVN",
                "MT_IPT_AUR", "MT_RSL_BRT", "MT_PRD_FIN_VAL_MOB", "MT_TIT_RVN_IDE", "MT_RSL_BRT_TOT", "MT_CUT_VTE_PTN", "MT_CHA_EXT", "MT_VTE_PTN", "MT_RSL_EPN",
                "MT_FLX_TRE_EPN", "MT_RSL_CRT", "MT_APV_MAC", "MT_AUR_CHA_FIN")));

        List<EditusListAmount> editusFinancialAccounts2 = new ArrayList<>();
        editusFinancialAccounts2.add(new EditusListAmount(new BigDecimal(10), Arrays.asList("MT_AUR_CRA_LNG_TER", "MT_AUR_RPL", "MT_DTE_LNG_TER_AEE", "MT_DTE_CRS_TER_FIN",
                "MT_PVS_ABR_TER", "MT_FDS_PRS", "MT_CRA_LNG_TER", "MT_CRA_ABR_TER", "MT_DTE_LNG_TER", "MT_DTE_ABR_TER", "MT_DTE_LNG_TER_COM", "MT_DTE_CRS_TER_SOC",
                "MT_AUR_DTE_CRS_TER", "MT_CRA_ETP_ABR_TER", "MT_CRA_ETP_LNG_TER", "MT_EPT_LNG_TER", "MT_ACT_IMM", "MT_ACT_CIR", "MT_PSF_FDS_PRS")));

        CurrencyDataDto currencyDataDto = new CurrencyDataDto();
        currencyDataDto.setBuyerRate(new BigDecimal(1.5));
        currencyDataDto.setSellerRate(new BigDecimal(1.6));

        EditusFinancialResultDto financialResultDto = DtoInitializationHelper.initialize(RFCPTPER, editusFinancialAccounts1);
        EditusFinancialBalanceDto financialBalanceDto = DtoInitializationHelper.initialize(10230668, "", "", "", "2016-12-30T23:27:02.759", "", "", INTEGRATED_AT,
                editusFinancialAccounts2, "RCS", currencyDataDto);

        JefAssertionHelper.assertNotNull(financialResultDto);
        JefAssertionHelper.assertNotNull(financialBalanceDto);
    }

    @Test
    void testGetMapEditusFinancialAccount() {
        List<Data> editusElement = new ArrayList<>();
        editusElement.add(dataOf("FINANCIAL_DOC_ACCOUNTS_ID", "105"));
        editusElement.add(dataOf("FINANCIAL_DOC_ACCOUNTS_AMOUNT", "101.0000"));

        Data editus = new Data();
        editus.setKey("FINANCIAL_DOC_ACCOUNTS[1]");
        editus.setValues(editusElement);
        editus.setStatus(StatusEnum.AVAILABLE);

        CustomerRiskHelper localHelper = newCustomerRiskHelper();

        assertDoesNotThrow(() -> localHelper.getMapEditusFinancialAccount(List.of(editus)));
    }

    /**
     * Replaces 4 near-identical blocks (insertion/maj for two third parties and two document types),
     * which only differed by thirdPartyId and docType.
     */
    @Test
    void testUpdateCustRating_variousThirdPartiesAndDocTypes() {
        List<Data> accounts = majMontant();

        List<Object[]> scenarios = List.of(
                new Object[]{NOIDTTIEI, "B"},
                new Object[]{NOIDTTIEM, "B"},
                new Object[]{NOIDTTIEI, "CPP"},
                new Object[]{NOIDTTIEM, "CPP"});

        for (Object[] scenario : scenarios) {
            Editus editus = buildFinancialEditus((Integer) scenario[0], (String) scenario[1], "CONSOLIDE", "EUR", accounts);
            assertDoesNotThrow(() -> customerRiskService.updateCustRating(editus));
        }
    }

    @Test
    public void testTraitementCustRating() throws RsaFaultException {
        Editus editus = buildFinancialEditus(NOIDTTIEI, "B", "CONSOLIDE", "EUR", majMontant());

        assertDoesNotThrow(() -> customerRiskHelper.traitementCustRating(editus));
        JefAssertionHelper.assertNotNull(customerRiskHelper);
    }

    private Data majTableauMontant(final String num, final String value1, final String value2) {
        Data montant = new Data();

        List<Data> financialDocAccounts0 = new ArrayList<>();
        financialDocAccounts0.add(dataOf("FINANCIAL_DOC_ACCOUNTS_ID", value1));
        financialDocAccounts0.add(dataOf("FINANCIAL_DOC_ACCOUNTS_AMOUNT", value2));

        montant.setKey("FINANCIAL_DOC_ACCOUNTS[" + num + "]");
        montant.setValues(financialDocAccounts0);
        montant.setStatus(StatusEnum.AVAILABLE);

        return montant;
    }

    private List<Data> majMontant() {
        List<Data> financialDocAccounts = new ArrayList<>();

        financialDocAccounts.add(majTableauMontant("1", "109", "109.0000"));
        financialDocAccounts.add(majTableauMontant("2", "101", "101.0000"));
        financialDocAccounts.add(majTableauMontant("3", "107", "107.0000"));
        financialDocAccounts.add(majTableauMontant("4", "111", "111.0000"));
        financialDocAccounts.add(majTableauMontant("5", "115", "115.0000"));
        financialDocAccounts.add(majTableauMontant("6", "125", "125.0000"));
        financialDocAccounts.add(majTableauMontant("7", "135", "135.0000"));
        financialDocAccounts.add(majTableauMontant("8", "153", "153.0000"));
        financialDocAccounts.add(majTableauMontant("8", "164", "164.0000"));
        financialDocAccounts.add(majTableauMontant("8", "163", "163.0000"));
        financialDocAccounts.add(majTableauMontant("8", "205", "205.0000"));
        financialDocAccounts.add(majTableauMontant("8", "169", "169.0000"));
        financialDocAccounts.add(majTableauMontant("8", "175", "175.0000"));
        financialDocAccounts.add(majTableauMontant("8", "181", "181.0000"));
        financialDocAccounts.add(majTableauMontant("8", "187", "187.0000"));
        financialDocAccounts.add(majTableauMontant("8", "203", "203.0000"));
        financialDocAccounts.add(majTableauMontant("8", "167", "167.0000"));
        financialDocAccounts.add(majTableauMontant("8", "177", "177.0000"));
        financialDocAccounts.add(majTableauMontant("8", "179", "179.0000"));
        financialDocAccounts.add(majTableauMontant("8", "185", "185.0000"));
        financialDocAccounts.add(majTableauMontant("8", "189", "1236.0000"));
        financialDocAccounts.add(majTableauMontant("8", "209", "209.0000"));
        financialDocAccounts.add(majTableauMontant("8", "195", "195.0000"));
        financialDocAccounts.add(majTableauMontant("8", "191", "191.0000"));
        financialDocAccounts.add(majTableauMontant("8", "197", "197.0000"));
        financialDocAccounts.add(majTableauMontant("8", "199", "199.0000"));
        financialDocAccounts.add(majTableauMontant("8", "201", "201.0000"));
        financialDocAccounts.add(majTableauMontant("8", "301", "301.0000"));
        financialDocAccounts.add(majTableauMontant("8", "303", "303.0000"));
        financialDocAccounts.add(majTableauMontant("8", "309", "309.0000"));
        financialDocAccounts.add(majTableauMontant("8", "319", "319.0000"));
        financialDocAccounts.add(majTableauMontant("8", "321", "321.0000"));
        financialDocAccounts.add(majTableauMontant("8", "335", "335.0000"));
        financialDocAccounts.add(majTableauMontant("8", "337", "337.0000"));
        financialDocAccounts.add(majTableauMontant("8", "333", "333.0000"));
        financialDocAccounts.add(majTableauMontant("8", "359", "359.0000"));
        financialDocAccounts.add(majTableauMontant("8", "371", "371.0000"));
        financialDocAccounts.add(majTableauMontant("8", "395", "395.0000"));
        financialDocAccounts.add(majTableauMontant("8", "393", "393.0000"));
        financialDocAccounts.add(majTableauMontant("8", "383", "383.0000"));
        financialDocAccounts.add(majTableauMontant("8", "365", "365.0000"));
        financialDocAccounts.add(majTableauMontant("8", "401", "401.0000"));
        financialDocAccounts.add(majTableauMontant("8", "445", "445.0000"));
        financialDocAccounts.add(majTableauMontant("8", "441", "441.0000"));
        financialDocAccounts.add(majTableauMontant("8", "357", "357.0000"));
        financialDocAccounts.add(majTableauMontant("8", "445", "445.0000"));
        financialDocAccounts.add(majTableauMontant("8", "441", "441.0000"));
        financialDocAccounts.add(majTableauMontant("8", "369", "369.0000"));
        financialDocAccounts.add(majTableauMontant("8", "375", "375.0000"));
        financialDocAccounts.add(majTableauMontant("8", "387", "387.0000"));
        financialDocAccounts.add(majTableauMontant("8", "381", "381.0000"));
        financialDocAccounts.add(majTableauMontant("8", "363", "363.0000"));
        financialDocAccounts.add(majTableauMontant("8", "399", "399.0000"));
        financialDocAccounts.add(majTableauMontant("8", "403", "403.0000"));
        financialDocAccounts.add(majTableauMontant("8", "405", "405.0000"));
        financialDocAccounts.add(majTableauMontant("8", "701", "701.0000"));
        financialDocAccounts.add(majTableauMontant("8", "703", "703.0000"));
        financialDocAccounts.add(majTableauMontant("8", "705", "705.0000"));
        financialDocAccounts.add(majTableauMontant("8", "713", "713.0000"));
        financialDocAccounts.add(majTableauMontant("8", "621", "621.0000"));
        financialDocAccounts.add(majTableauMontant("8", "671", "671.0000"));
        financialDocAccounts.add(majTableauMontant("8", "601", "601.0000"));
        financialDocAccounts.add(majTableauMontant("8", "603", "603.0000"));
        financialDocAccounts.add(majTableauMontant("8", "651", "651.0000"));
        financialDocAccounts.add(majTableauMontant("8", "605", "605.0000"));
        financialDocAccounts.add(majTableauMontant("8", "621", "621.0000"));
        financialDocAccounts.add(majTableauMontant("8", "657", "657.0000"));
        financialDocAccounts.add(majTableauMontant("8", "659", "659.0000"));
        financialDocAccounts.add(majTableauMontant("8", "661", "661.0000"));
        financialDocAccounts.add(majTableauMontant("8", "715", "715.0000"));
        financialDocAccounts.add(majTableauMontant("8", "721", "721.0000"));
        financialDocAccounts.add(majTableauMontant("8", "727", "727.0000"));
        financialDocAccounts.add(majTableauMontant("8", "629", "629.0000"));
        financialDocAccounts.add(majTableauMontant("8", "631", "631.0000"));
        financialDocAccounts.add(majTableauMontant("8", "665", "665.0000"));
        financialDocAccounts.add(majTableauMontant("8", "609", "609.0000"));
        financialDocAccounts.add(majTableauMontant("8", "667", "667.0000"));
        financialDocAccounts.add(majTableauMontant("8", "635", "635.0000"));
        financialDocAccounts.add(majTableauMontant("1", "637", "637.0000"));

        return financialDocAccounts;
    }

    @Test
    public void testUpdateCustRatingByRCSTypeAndThp() {
        EditusForUpdate editusForUpdate = new EditusForUpdate();
        editusForUpdate.setCatDon("FINC");
        editusForUpdate.setRcsNumber("B0811");
        editusForUpdate.setThirdParty(thirdPartyWithId(10230668));

        assertDoesNotThrow(() -> customerRiskService.updateCustRatingByRCSTypeAndThp(editusForUpdate));
    }

    @Test
    public void testCompareOldAndNewVersionFinancialBalanceFromEditus() {
        EditusFinancialBalanceDto editusFinancialBalanceDto = new EditusFinancialBalanceDto();
        editusFinancialBalanceDto.setMontantAcompteLongTerme(new BigDecimal(582));
        editusFinancialBalanceDto.setMontantDetteCourtTermeEffet(new BigDecimal(583));
        editusFinancialBalanceDto.setMontantResultatReporte(new BigDecimal(584));
        editusFinancialBalanceDto.setDateArreteCompte("30/11/2016");

        ThirdParty thirdParty = thirdPartyWithId(10230668);

        assertDoesNotThrow(() -> customerRiskCompareModificationHelper.compareOldAndNewVersionFinancialBalanceFromEditus(thirdParty, "B0811", "14/02/2019", editusFinancialBalanceDto));
    }

    @Test
    public void testCompareOldAndNewVersionFinancialResultFromEditus() {
        EditusFinancialResultDto editusFinancialResultDto = new EditusFinancialResultDto();
        editusFinancialResultDto.setMontantAmortissementActif(new BigDecimal(582));
        editusFinancialResultDto.setMontantAutreChargeFinanciere(new BigDecimal(583));
        editusFinancialResultDto.setMontantChiffreAffaire(new BigDecimal(584));

        ThirdParty thirdParty = thirdPartyWithId(10230668);

        assertDoesNotThrow(() -> customerRiskCompareModificationHelper.compareOldAndNewVersionFinancialResultFromEditus(thirdParty, "B0811", "14/02/2019", editusFinancialResultDto, "30/11/2016"));
    }

    @Test
    public void testCompareAmount() {
        String ligne = customerRiskCompareModificationHelper.compareAmount("Montant", BigDecimal.TEN, BigDecimal.ONE);

        JefAssertionHelper.assertNotNull(ligne);
    }

    @Test
    public void testEmailSender() throws GeneralSecurityException {
        String mailWithDifferences = customerRiskCompareModificationHelper.compareAmount("Montant", BigDecimal.TEN, BigDecimal.ONE);
        JefAssertionHelper.assertNotNull(mailWithDifferences);

        assertDoesNotThrow(() -> customerRiskCompareModificationHelper.emailSender("entete", "Balance", mailWithDifferences));
    }

    @Test
    public void testInsertionTTie381() {
        ThirdParty thirdParty = thirdPartyWithId(10230668);
        Editus editus = buildFinancialEditus(10230668, "B", "CONSOLIDE", "EUR", majMontant());

        List<EditusListAmount> editusFinancialAccounts = customerRiskHelper.getMapEditusFinancialAccount(editus.getCompanyEditus().getData());
        JefAssertionHelper.assertNotNull(editusFinancialAccounts);

        assertDoesNotThrow(() -> customerRiskHelper.recherchePeriodicAccountReference(thirdParty, "30/06/2016"));
    }

    @Test
    public void testTraitementInjectionDonneesResultat() {
        ThirdParty thirdParty = thirdPartyWithId(10230668);
        Editus editus = buildFinancialEditus(10230668, "CPP", "CONSOLIDE", "EUR", majMontant());

        assertDoesNotThrow(() -> customerRiskHelper.traitementInjectionDonneesCompteResultat(thirdParty, editus, 'O', "", "", "RADO"));
    }

    @Test
    public void testCalculTraitement() {
        boolean isFinancialDocScope = true;
        char validationCompte = 'N';
        String codeOrigineSaisie = "RADO";

        assertDoesNotThrow(() -> customerRiskHelper.calculTraitement(true, true, true, false, isFinancialDocScope, validationCompte, codeOrigineSaisie));
        assertDoesNotThrow(() -> customerRiskHelper.calculTraitement(true, true, false, true, isFinancialDocScope, validationCompte, codeOrigineSaisie));
        assertDoesNotThrow(() -> customerRiskHelper.calculTraitement(false, true, true, false, isFinancialDocScope, validationCompte, codeOrigineSaisie));
        assertDoesNotThrow(() -> customerRiskHelper.calculTraitement(false, true, false, true, isFinancialDocScope, validationCompte, codeOrigineSaisie));
    }

    @Test
    void testReadDataHubCompteResultat() {
        EditusForUpdate editusForUpdate = new EditusForUpdate();
        editusForUpdate.setCatDon("FINB");
        editusForUpdate.setRcsNumber("");
        editusForUpdate.setThirdParty(thirdPartyWithId(10230668));

        assertDoesNotThrow(() -> customerRiskHelper.readDataHubCompteResultat(editusForUpdate));
    }

    /**
     * Replaces testOperationSurTable and testOperationSurTableRechercheChangeKo,
     * which only differed by the account currency (USD vs EUR).
     */
    @ParameterizedTest(name = "devise={0}")
    @MethodSource("operationSurTableScenarios")
    void testOperationSurTable(String devise) {
        Editus editus = buildEditusForOperationSurTable(devise);
        Data lastAccountsData = editus.getCompanyEditus().getData().get(editus.getCompanyEditus().getData().size() - 1);

        for (String typeOperation : List.of("INSERT371", "INSERT381", "MAJ371", "MAJ381")) {
            assertDoesNotThrow(() -> customerRiskHelper.operationSurTable(typeOperation, editus, "2016-09-31", "2016-12-31", devise, "2017-07-03", "CONSOLIDE",
                    lastAccountsData, "S", 'N', "2016-12-31", "RADO", "RCS"));
        }
    }

    private static Stream<Arguments> operationSurTableScenarios() {
        return Stream.of(Arguments.of("USD"), Arguments.of("EUR"));
    }

    @Test
    public void testCalculPeriodicAccountReference() {
        assertDoesNotThrow(() -> customerRiskHelper.calculPeriodicAccountReference(thirdPartyWithId(10230668)));
    }

    @Test
    public void testIsTraitementOk() {
        Editus editus = buildFinancialEditus(10441658, "CPP", "CONSOLIDE", "EUR", majMontant());

        assertDoesNotThrow(() -> customerRiskHelper.isTraitementOk(editus));
    }

    @Test
    public void testCheckTTIE311() {
        assertDoesNotThrow(() -> customerRiskHelper.checkTTIE311(thirdPartyWithId(10230668)));
    }

    @Test
    public void testReadAbonnement() {
        List<RCSL> rcSLList = customerRiskHelper.readAbonnement();
        JefAssertionHelper.assertNotNull(rcSLList);
    }

    @Test
    public void testIsTraitmentIsOkForInsert() {
        List<RCSL> rcSLList = customerRiskHelper.readAbonnement("B220756");
        JefAssertionHelper.assertNotNull(rcSLList);
    }

    @Test
    public void testBgMatHelper() {
        DevDto devDto = new DevDto();
        devDto.setDateArreteCompte("30/12/2009");
        devDto.setIsoCode("USD");

        assertDoesNotThrow(() -> customerRiskHelper.extractExchangeRate(devDto));
    }

    @Test
    void testUpdateCustRating_withNullEditus_doesNothing() {
        assertDoesNotThrow(() -> customerRiskServiceExporter.updateCustRating(null));
    }

    @Test
    void testUpdateCustRating_withEmptyThirdPartyList_logsMessage() throws Exception {
        Mockito.when(customerRiskHelper.getNoIdtTieForRCLS(any())).thenReturn(Collections.emptyList());
        Mockito.when(customerRiskHelper.isTraitementOk(any())).thenReturn(true);

        customerRiskServiceExporter.updateCustRating(getEditus());

        Mockito.verify(customerRiskHelper).afficheLogger(contains("Pas de données"), anyString());
        Mockito.verify(customerRiskHelper, never()).traitementCustRating(any());
    }

    @Test
    void testUpdateCustRating_withThirdPartyList_processesEachParty() throws Exception {
        ThirdParty tp = thirdPartyWithId(NOIDTTIEM);

        Mockito.when(customerRiskHelper.isTraitementOk(any())).thenReturn(true);
        Mockito.when(customerRiskHelper.getNoIdtTieForRCLS(any())).thenReturn(List.of(tp));

        customerRiskServiceExporter.updateCustRating(getEditus());

        Mockito.verify(customerRiskHelper).traitementCustRating(any());
    }

    @Test
    void testUpdateCustRating_withTraitementCustRatingThrowsException() throws Exception {
        ThirdParty tp = thirdPartyWithId(NOIDTTIEM);

        Mockito.when(customerRiskHelper.isTraitementOk(any())).thenReturn(true);
        Mockito.when(customerRiskHelper.getNoIdtTieForRCLS(any())).thenReturn(List.of(tp));

        doThrow(new RsaFaultException(E)).when(customerRiskHelper).traitementCustRating(any());

        assertDoesNotThrow(() -> customerRiskServiceExporter.updateCustRating(getEditus()));
    }

    private Editus getEditus() {
        Editus editus = new Editus();
        Company company = new Company();
        company.setIntegratedAt(INTEGRATED_AT);
        company.setDocumentType(DocumentTypeEnum.FINANCIAL);
        editus.setCompanyEditus(company);

        List<Data> amounts = new ArrayList<>();
        amounts.add(dataOf("FINANCIAL_DOC_YEAR_START", "2016-09-30T23:00:00Z"));

        editus.getCompanyEditus().setData(amounts);
        editus.setIdThirdParty(NOIDTTIEI);

        return editus;
    }
}
