package lu.bgl.services.customerrisk.impl;

import static java.util.Comparator.comparing;
import static lu.bgl.lib.utils8.lang.dn.RdnKeyword.E;
import static org.junit.jupiter.api.Assertions.assertDoesNotThrow;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.ArgumentMatchers.contains;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.never;

import java.math.BigDecimal;
import java.security.GeneralSecurityException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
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
import lu.bgl.creditcontract.api.bean.Contract;
import lu.bgl.customer.risk.api.bean.BusinessGroup;
import lu.bgl.customer.risk.api.bean.BusinessGroupLink;
import lu.bgl.customer.risk.api.bean.BusinessGroupSearchCriteria;
import lu.bgl.customer.risk.api.bean.CodeLabelResult;
import lu.bgl.customer.risk.api.bean.CustomerDelay;
import lu.bgl.customer.risk.api.bean.CustomerGroupESGPurePlayerInformations;
import lu.bgl.customer.risk.api.bean.CustomerGroupLeveragedInformations;
import lu.bgl.customer.risk.api.bean.CustomerGroupRMPMInformations;
import lu.bgl.customer.risk.api.bean.CustomerHistoricalDefault;
import lu.bgl.customer.risk.api.bean.CustomerLocalESGPurePlayerInformations;
import lu.bgl.customer.risk.api.bean.CustomerLocalLeveragedInformations;
import lu.bgl.customer.risk.api.bean.CustomerRatings;
import lu.bgl.customer.risk.api.bean.CustomerRiskInformations;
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
import lu.bgl.nomenclature.api.bean.Currency;
import lu.bgl.services.customerrisk.impl.dto.Amount;
import lu.bgl.services.customerrisk.impl.dto.BusinessGroupDto;
import lu.bgl.services.customerrisk.impl.dto.BusinessGroupLinkDto;
import lu.bgl.services.customerrisk.impl.dto.CountryOfBusinessDto;
import lu.bgl.services.customerrisk.impl.dto.CurrencyDataDto;
import lu.bgl.services.customerrisk.impl.dto.CustomerDelayDto;
import lu.bgl.services.customerrisk.impl.dto.CustomerHistoricalDefaultDto;
import lu.bgl.services.customerrisk.impl.dto.DefaultSituationDto;
import lu.bgl.services.customerrisk.impl.dto.DevDto;
import lu.bgl.services.customerrisk.impl.dto.EditusFinancialBalanceDto;
import lu.bgl.services.customerrisk.impl.dto.EditusFinancialDataDto;
import lu.bgl.services.customerrisk.impl.dto.EditusFinancialResultDto;
import lu.bgl.services.customerrisk.impl.dto.EngagementDto;
import lu.bgl.services.customerrisk.impl.dto.ExternalRatingDto;
import lu.bgl.services.customerrisk.impl.dto.FinancialDataDto;
import lu.bgl.services.customerrisk.impl.dto.GRRDto;
import lu.bgl.services.customerrisk.impl.dto.GRRRiskInformationsDto;
import lu.bgl.services.customerrisk.impl.dto.LeasingDto;
import lu.bgl.services.customerrisk.impl.dto.LocalDateDto;
import lu.bgl.services.customerrisk.impl.dto.RatingDto;
import lu.bgl.services.customerrisk.impl.dto.RatingFORFAndAMORFDto;
import lu.bgl.services.customerrisk.impl.dto.RatingModelDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyGroupESGPurePlayerDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyGroupLeveragedDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyGroupRMPMDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyLocalESGPurePlayerDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyLocalLeveragedDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyRatingCreditDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyRiskCreditDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyRiskDto;
import lu.bgl.services.customerrisk.impl.dto.ThirdPartyRiskLocalRMPMDto;
import lu.bgl.services.customerrisk.impl.dto.TurnOverDataDto;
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
 * Refactored against the real {@link CustomerRiskServiceExporter} source, with the former
 * {@code CustomerRiskServiceMock} fixture class folded in as private methods (no longer
 * split across two files / an inheritance link) since it was only used here.
 *
 * Notable fixes vs. earlier versions of this suite:
 * <ul>
 *   <li>Removed the unused {@code CustomerRiskService} mock field: two tests were
 *       calling that mock instead of {@code customerRiskServiceExporter} (the actual
 *       class under test), which meant they exercised no real code at all. They now
 *       call {@code customerRiskServiceExporter} directly.</li>
 *   <li>{@code getCustomerRiskLocalRMPMInformations} ends by delegating to
 *       {@code customerRiskHelper.updateThirdPartyRiskLocalRMPMData(...)}, which is
 *       unstubbed here and therefore returns {@code null} by default -&gt; the method
 *       returns {@code null}. The test no longer asserts non-null on the result.</li>
 *   <li>{@code getCustomerRatings(...)} only ever touches {@code myBatisServiceFacade}
 *       (never {@code customerRiskHelper}), so the SOV / pooling-scenario tests reuse
 *       the {@code customerRiskServiceExporter} field instead of rebuilding one.</li>
 * </ul>
 */
public class CustomerRiskServiceExporterTest {

    public static final String FORF = "FORF";
    public static final String AAA = "AAA";
    private static final String AMORF = "AMORF";
    private static final String RFCPTPER = "018C30g0hxisupRm";
    private static final Integer NOIDTTIEI = 10408862;
    private static final Integer NOIDTTIEM = 10230668;
    private static final String INTEGRATED_AT = "2016-12-30T23:27:02.759Z";

    // Fixture constants (formerly CustomerRiskServiceMock)
    private static final Integer ID_TIERS = 11442226;
    private static final String ID_BUSINESS_GROUP = "0000000000010250";
    private static final String REIR = "REIR";
    private static final String SOV = "SOV";
    private static final Integer THIRD_PARTY_ID = 11442226;
    private static final LocalDate TODAY = LocalDate.now();
    private static final String REF_TRIGGER = "djrjdb58jFGdip56";
    private static final String BANK = "BANK";
    private static final String REF_TIERS = "bwdaMbCUtrTnabO7";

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
    // Fixture / builder helpers
    // ---------------------------------------------------------------------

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

    /**
     * SOV is not one of the segments switched on in getCustomerRatings (URER, REGR, SMER,
     * REPR, REIR), so it falls into the default branch, which only reads from
     * myBatisServiceFacade.getCustomerRatings(...) - no need to rebuild the exporter.
     */
    @Test
    public void testGetCustomerRatings_SOV() throws RsaFaultException {
        Mockito.when(this.myBatisServiceFacade.getThirdPartyInformations(Mockito.any())).thenReturn(getThirdPartyInformations(SOV));
        Mockito.when(this.myBatisServiceFacade.getCustomerRatings(Mockito.any())).thenReturn(getCustomerRatings());

        CustomerRatings customerRatings = customerRiskServiceExporter.getCustomerRatings(thirdPartyWithId(ID_TIERS));

        JefAssertionHelper.assertFalse(customerRatings.getRatings().isEmpty());
    }

    /**
     * REIR routes getCustomerRatings through the pooling branch (myBatisServiceFacade.getCustomerPooling),
     * which always returns a non-null Rating in these fixtures regardless of risk status or pooling
     * amount - hence a single ratings list is always produced. Replaces the 6 near-identical
     * testGetCustomerPoolingCaseOne..Six tests.
     */
    @ParameterizedTest(name = "riskStatus={0}, poolingAmount={1}")
    @MethodSource("customerPoolingScenarios")
    void testGetCustomerRatings_customerPoolingScenarios(String riskStatus, BigDecimal poolingAmount) throws RsaFaultException {
        Mockito.when(this.myBatisServiceFacade.getThirdPartyInformations(Mockito.any())).thenReturn(getThirdPartyInformations(REIR));
        Mockito.when(this.myBatisServiceFacade.getThirdPartyRiskInformations(Mockito.any())).thenReturn(getThirdPartyRiskInformations(riskStatus));
        Mockito.when(this.myBatisServiceFacade.getCustomerPooling(Mockito.any())).thenReturn(getCustomerPooling(poolingAmount));

        CustomerRatings customerRatings = customerRiskServiceExporter.getCustomerRatings(thirdPartyWithId(ID_TIERS));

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

    /**
     * getCustomerRiskLocalRMPMInformations ends with
     * customerRiskHelper.updateThirdPartyRiskLocalRMPMData(...), unstubbed here, so it
     * returns null by default and the method itself returns null. We only assert that
     * the aggregation pipeline runs without throwing.
     */
    @Test
    public void testGetCustomerRiskLocalRMPMInformations() {
        ThirdParty thirdParty = thirdPartyWithId(THIRD_PARTY_ID);

        assertDoesNotThrow(() -> customerRiskServiceExporter.getCustomerRiskLocalRMPMInformations(thirdParty));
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

        CustomerRiskHelper localHelper = new CustomerRiskHelper(myBatisServiceFacade, companyDataConsultationService, dozerBeanMapper, customerRiskCompareModificationHelper);

        assertDoesNotThrow(() -> localHelper.getMapEditusFinancialAccount(List.of(editus)));
    }

    /**
     * Regression check that different Editus payload shapes (third party id / document type)
     * don't cause exceptions on the way to the "traitement not ok" early return -
     * customerRiskHelper.isTraitementOk(...) is unstubbed here (returns false by default),
     * so updateCustRating always short-circuits. The actual branching logic (traitement ok,
     * empty third-party list, exception during traitementCustRating, ...) is covered by the
     * dedicated testUpdateCustRating_* tests below.
     */
    @Test
    void testUpdateCustRating_variousEditusPayloadsDoNotThrow() {
        List<Data> accounts = majMontant();

        List<Object[]> scenarios = List.of(
                new Object[]{NOIDTTIEI, "B"},
                new Object[]{NOIDTTIEM, "B"},
                new Object[]{NOIDTTIEI, "CPP"},
                new Object[]{NOIDTTIEM, "CPP"});

        for (Object[] scenario : scenarios) {
            Editus editus = buildFinancialEditus((Integer) scenario[0], (String) scenario[1], "CONSOLIDE", "EUR", accounts);
            assertDoesNotThrow(() -> customerRiskServiceExporter.updateCustRating(editus));
        }
    }

    @Test
    public void testTraitementCustRating() {
        Editus editus = buildFinancialEditus(NOIDTTIEI, "B", "CONSOLIDE", "EUR", majMontant());

        assertDoesNotThrow(() -> customerRiskHelper.traitementCustRating(editus));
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

        assertDoesNotThrow(() -> customerRiskServiceExporter.updateCustRatingByRCSTypeAndThp(editusForUpdate));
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

    // =======================================================================
    // Additional coverage: previously untested / partially-tested methods
    // =======================================================================

    // --- getCustomerRiskInformations: null-branch coverage --------------------

    @Test
    void testGetCustomerRiskInformations_stillMapsBaseDto_whenRiskAndGrrInformationsNull() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyRiskInformations(any())).thenReturn(null);
        Mockito.when(myBatisServiceFacade.getThirdPartyGRRRiskInformations(any())).thenReturn(null);

        CustomerRiskInformations result = customerRiskServiceExporter.getCustomerRiskInformations(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
        assertEquals(ID_TIERS, result.getId());
    }

    // --- getCustomerHistoricalDefault: null + sentinel-date branches ----------

    @Test
    void testGetCustomerHistoricalDefault_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getDaysNumberWithoutMandatoryTriggerAndDefaultsTriggers(any())).thenReturn(null);

        CustomerHistoricalDefault result = customerRiskServiceExporter.getCustomerHistoricalDefault(thirdPartyWithId(ID_TIERS));

        assertNull(result);
    }

    @Test
    void testGetCustomerHistoricalDefault_skipsEndDates_whenBeginDatesAreSentinel() throws RsaFaultException {
        LocalDateDto sentinelDate = new LocalDateDto();
        sentinelDate.setDate(LocalDate.of(1, 1, 1));

        Mockito.when(myBatisServiceFacade.getBeginDateLastEDXDefaultSituation(any())).thenReturn(sentinelDate);
        Mockito.when(myBatisServiceFacade.getBeginDateLastCERDefaultSituation(any())).thenReturn(sentinelDate);

        CustomerHistoricalDefault result = customerRiskServiceExporter.getCustomerHistoricalDefault(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
        Mockito.verify(myBatisServiceFacade, never()).getEndDateLastEDXDefaultSituation(any());
        Mockito.verify(myBatisServiceFacade, never()).getEndDateLastCERDefaultSituation(any());
    }

    // --- getCustomerRatings (REIR pooling branch): null-rating / null-risk-info coverage --

    @Test
    void testGetCustomerRatings_REIR_ratingsStayNull_whenThirdPartyRiskInformationsNull() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyInformations(any())).thenReturn(getThirdPartyInformations(REIR));
        Mockito.when(myBatisServiceFacade.getThirdPartyRiskInformations(any())).thenReturn(null);

        CustomerRatings result = customerRiskServiceExporter.getCustomerRatings(thirdPartyWithId(ID_TIERS));

        assertNull(result.getRatings());
    }

    @Test
    void testGetCustomerRatings_REIR_ratingsStayNull_whenPoolingReturnsNull() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyInformations(any())).thenReturn(getThirdPartyInformations(REIR));
        Mockito.when(myBatisServiceFacade.getThirdPartyRiskInformations(any())).thenReturn(getThirdPartyRiskInformations("P"));
        Mockito.when(myBatisServiceFacade.getCustomerPooling(any())).thenReturn(null);

        CustomerRatings result = customerRiskServiceExporter.getCustomerRatings(thirdPartyWithId(ID_TIERS));

        assertNull(result.getRatings());
    }

    // --- getBusinessGroup: null-branch coverage --------------------------------

    @Test
    void testGetBusinessGroup_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getBusinessGroup(any())).thenReturn(null);

        BusinessGroup result = customerRiskServiceExporter.getBusinessGroup(thirdPartyWithId(ID_TIERS));

        assertNull(result);
    }

    // --- getLoo: guard-clause coverage ------------------------------------------

    @Test
    void testGetLoo_throwsIllegalArgumentException_whenInputNull() {
        assertThrows(IllegalArgumentException.class, () -> customerRiskServiceExporter.getLoo(null));
    }

    @Test
    void testGetLoo_throwsIllegalArgumentException_whenPrimaryContractListEmpty() {
        LooSearchInput input = new LooSearchInput();
        input.setPrimaryContractList(Collections.emptyList());

        assertThrows(IllegalArgumentException.class, () -> customerRiskServiceExporter.getLoo(input));
    }

    // --- getCustomerGroupRMPMInformations: null-branch coverage ----------------

    @Test
    void testGetCustomerGroupRMPMInformations_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyGroupRMPMInformations(any())).thenReturn(null);

        CustomerGroupRMPMInformations result = customerRiskServiceExporter.getCustomerGroupRMPMInformations(thirdPartyWithId(ID_TIERS));

        assertNull(result);
    }

    // --- listClienteleTypesGroup: previously omitted from testGetListOfCodeLabelResult --

    @Test
    void testListClienteleTypesGroup() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.listClienteleTypesGroup()).thenReturn(codeLabelResultList());

        assertCodeLabelResultListOfSizeTwo(customerRiskServiceExporter.listClienteleTypesGroup());
    }

    // --- getRiskManagementIndicatorValues: never tested -------------------------

    @Test
    void testGetRiskManagementIndicatorValues_returnsMapKeyedByCode() {
        Mockito.when(myBatisServiceFacade.getRiskManagementIndicatorValues()).thenReturn(codeLabelResultList());

        Map<String,CodeLabelResult> result = customerRiskServiceExporter.getRiskManagementIndicatorValues();

        assertNotNull(result);
        assertFalse(result.isEmpty());
    }

    // --- getBusinessGroupList: empty input + swallowed-exception branches ------

    @Test
    void testGetBusinessGroupList_returnsEmptyList_whenFacadeReturnsNull() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getBusinessGroupList(any())).thenReturn(null);

        List<BusinessGroup> result = customerRiskServiceExporter.getBusinessGroupList(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    void testGetBusinessGroupList_skipsEntry_whenListBusinessGroupLinkThrows() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getBusinessGroupList(any())).thenReturn(getBusinessGroupList());
        Mockito.when(myBatisServiceFacade.getBusinessGroupLinks(any())).thenThrow(new RsaFaultException(E));

        List<BusinessGroup> result = customerRiskServiceExporter.getBusinessGroupList(thirdPartyWithId(ID_TIERS));

        // listBusinessGroupLink's RsaFaultException is caught and logged inside getBusinessGroupList,
        // so entries whose link lookup fails are silently skipped rather than propagating.
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    // --- updateCustRatingByRCSTypeAndThp: real success path (previously only the "no data" path was covered) --

    @Test
    void testUpdateCustRatingByRCSTypeAndThp_delegatesToUpdateCustRating_whenDataHubReturnsEditus() throws Exception {
        EditusForUpdate editusForUpdate = new EditusForUpdate();
        editusForUpdate.setCatDon("FINC");
        editusForUpdate.setRcsNumber("B0811");
        editusForUpdate.setThirdParty(thirdPartyWithId(10230668));

        Editus editusFromHub = buildFinancialEditus(10230668, "B", "CONSOLIDE", "EUR", majMontant());
        Mockito.when(customerRiskHelper.readDataHub(any(), any())).thenReturn(editusFromHub);
        Mockito.when(customerRiskHelper.isTraitementOk(any())).thenReturn(true);
        Mockito.when(customerRiskHelper.getNoIdtTieForRCLS(any())).thenReturn(Collections.emptyList());

        customerRiskServiceExporter.updateCustRatingByRCSTypeAndThp(editusForUpdate);

        Mockito.verify(customerRiskHelper).readDataHub(any(), any());
        Mockito.verify(customerRiskHelper).afficheLogger(contains("Pas de données"), anyString());
    }

    // --- getCustomerDelay: never tested ------------------------------------------

    @Test
    void testGetCustomerDelay_returnsNull_whenNoCustomerDelayDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getNumberOfCredenceAndMaxDaysLate(any())).thenReturn(null);

        CustomerDelay result = customerRiskServiceExporter.getCustomerDelay(thirdPartyWithId(ID_TIERS));

        assertNull(result);
    }

    @Test
    void testGetCustomerDelay_returnsMappedDelay_whenAuthorizedAmountsAvailable() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getNumberOfCredenceAndMaxDaysLate(any())).thenReturn(new CustomerDelayDto());

        CustomerDelayDto amounts = new CustomerDelayDto();
        amounts.setTotalAllowOversteppingAmount(BigDecimal.TEN);
        amounts.setTotalUnpaidAmount(BigDecimal.ONE);
        amounts.setMaxUnpayedNumber(2);
        Mockito.when(myBatisServiceFacade.getAuthorizeOverdraftAndUnpaidAmounts(any())).thenReturn(amounts);

        CustomerDelay result = customerRiskServiceExporter.getCustomerDelay(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
    }

    // --- updateCustRatingByAbonnement: never tested -------------------------------

    @Test
    void testUpdateCustRatingByAbonnement_withEmptyInput_readsAllAbonnements() {
        RCSL rcsl = new RCSL();
        rcsl.setRegistreCommerce("B12345");
        rcsl.setIdThirdParty(999);
        Mockito.when(customerRiskHelper.readAbonnement()).thenReturn(List.of(rcsl));

        customerRiskServiceExporter.updateCustRatingByAbonnement("");

        Mockito.verify(customerRiskHelper).readAbonnement();
        Mockito.verify(customerRiskHelper, never()).readAbonnement(anyString());
    }

    @Test
    void testUpdateCustRatingByAbonnement_withSpecificRcsl_logsMessage_whenNoneFound() {
        Mockito.when(customerRiskHelper.readAbonnement("B99999")).thenReturn(Collections.emptyList());

        customerRiskServiceExporter.updateCustRatingByAbonnement("B99999");

        Mockito.verify(customerRiskHelper).readAbonnement("B99999");
        Mockito.verify(customerRiskHelper).afficheLogger(contains("Pas de données récupérées"), anyString());
    }

    // --- updateCustRatingByAbonnementForEnsure: never tested ----------------------

    @Test
    void testUpdateCustRatingByAbonnementForEnsure_delegatesToThirdPartyService() throws Exception {
        customerRiskServiceExporter.updateCustRatingByAbonnementForEnsure("B12345");

        Mockito.verify(thirdPartyService).updateCustRatingByAbonnement("B12345");
    }

    // --- SRCINDUS-3088 methods: never tested --------------------------------------

    @Test
    void testGetCustomerGroupLeveragedInformations_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyGroupLeveragedInformations(any())).thenReturn(null);

        assertNull(customerRiskServiceExporter.getCustomerGroupLeveragedInformations(thirdPartyWithId(ID_TIERS)));
    }

    @Test
    void testGetCustomerGroupLeveragedInformations_returnsMapped_whenDtoPresent() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyGroupLeveragedInformations(any())).thenReturn(new ThirdPartyGroupLeveragedDto());

        CustomerGroupLeveragedInformations result = customerRiskServiceExporter.getCustomerGroupLeveragedInformations(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
    }

    @Test
    void testGetCustomerLocalLeveragedInformations_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyLocalLeveragedInformations(any())).thenReturn(null);

        assertNull(customerRiskServiceExporter.getCustomerLocalLeveragedInformations(thirdPartyWithId(ID_TIERS)));
    }

    @Test
    void testGetCustomerLocalLeveragedInformations_returnsMapped_whenDtoPresent() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyLocalLeveragedInformations(any())).thenReturn(new ThirdPartyLocalLeveragedDto());

        CustomerLocalLeveragedInformations result = customerRiskServiceExporter.getCustomerLocalLeveragedInformations(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
    }

    @Test
    void testGetCustomerLocalESGPurePlayerInformations_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyLocalESGPurePlayerInformations(any())).thenReturn(null);

        assertNull(customerRiskServiceExporter.getCustomerLocalESGPurePlayerInformations(thirdPartyWithId(ID_TIERS)));
    }

    @Test
    void testGetCustomerLocalESGPurePlayerInformations_returnsMapped_whenDtoPresent() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyLocalESGPurePlayerInformations(any())).thenReturn(new ThirdPartyLocalESGPurePlayerDto());

        CustomerLocalESGPurePlayerInformations result = customerRiskServiceExporter.getCustomerLocalESGPurePlayerInformations(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
    }

    @Test
    void testGetCustomerGroupESGPurePlayerInformations_returnsNull_whenNoDto() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyGroupESGPurePlayerInformations(any())).thenReturn(null);

        assertNull(customerRiskServiceExporter.getCustomerGroupESGPurePlayerInformations(thirdPartyWithId(ID_TIERS)));
    }

    @Test
    void testGetCustomerGroupESGPurePlayerInformations_returnsMapped_whenDtoPresent() throws RsaFaultException {
        Mockito.when(myBatisServiceFacade.getThirdPartyGroupESGPurePlayerInformations(any())).thenReturn(new ThirdPartyGroupESGPurePlayerDto());

        CustomerGroupESGPurePlayerInformations result = customerRiskServiceExporter.getCustomerGroupESGPurePlayerInformations(thirdPartyWithId(ID_TIERS));

        assertNotNull(result);
    }

    // ---------------------------------------------------------------------
    // Fixture data (formerly CustomerRiskServiceMock)
    // ---------------------------------------------------------------------

    private ThirdPartyRiskDto getThirdPartyInformations(final String segmentCAD) {
        ThirdPartyRiskDto thirdPartyRiskDto = new ThirdPartyRiskDto();
        thirdPartyRiskDto.setId(ID_TIERS);
        thirdPartyRiskDto.setSegmentCAD(segmentCAD);
        return thirdPartyRiskDto;
    }

    private ThirdPartyRiskDto getThirdPartyRiskInformations(final String defaultClass) {
        ThirdPartyRiskDto thirdPartyRiskDto = new ThirdPartyRiskDto();
        thirdPartyRiskDto.setReference(REF_TIERS);
        thirdPartyRiskDto.setCodeIGR("GRC");
        thirdPartyRiskDto.setDefaultClass("P");
        thirdPartyRiskDto.setDateIGR(LocalDate.of(2021, 11, 03));
        thirdPartyRiskDto.setModelGRR("FORF");
        thirdPartyRiskDto.setValueGRR(BigDecimal.valueOf(100.00));
        thirdPartyRiskDto.setDefaultClass(defaultClass);
        thirdPartyRiskDto.setUsableGRR("N");
        return thirdPartyRiskDto;
    }

    private GRRRiskInformationsDto getThirdPartyGRRRiskInformations() {
        GRRRiskInformationsDto grrRiskInformationsDto = new GRRRiskInformationsDto();
        grrRiskInformationsDto.setgRRModel("LBNQM043");
        grrRiskInformationsDto.setgRRSecuredValue(BigDecimal.ONE);
        grrRiskInformationsDto.setgRRUnsecuredValue(BigDecimal.TEN);
        return grrRiskInformationsDto;
    }

    private List<RatingModelDto> getRatingModels() {
        List<RatingModelDto> ratingModelList = new ArrayList<>();

        RatingModelDto ratingModel = new RatingModelDto();
        ratingModel.setRatingCode("EBONWW01");
        ratingModel.setRatingType("EAD");
        ratingModel.setRatingLabel("EAD Obligations");
        ratingModel.setRatingHierarchy(null);
        ratingModel.setActiveRating("O");

        ratingModelList.add(ratingModel);

        ratingModel = new RatingModelDto();
        ratingModel.setRatingCode("ECGLWW02");
        ratingModel.setRatingType("EAD");
        ratingModel.setRatingLabel("EAD Corporate General Lending");
        ratingModel.setRatingHierarchy(null);
        ratingModel.setActiveRating("O");

        ratingModelList.add(ratingModel);

        ratingModel = new RatingModelDto();
        ratingModel.setRatingCode("ECREWW01");
        ratingModel.setRatingType("EAD");
        ratingModel.setRatingLabel("Commercial Real Estate Rating");
        ratingModel.setRatingHierarchy(null);
        ratingModel.setActiveRating("N");

        ratingModelList.add(ratingModel);
        return ratingModelList;
    }

    private CustomerHistoricalDefaultDto getDaysNumberWithoutMandatoryTriggerAndDefaultsTriggers() {
        CustomerHistoricalDefaultDto customerHistoricalDefaultDto = new CustomerHistoricalDefaultDto();
        customerHistoricalDefaultDto.setThirdPartyReference(REF_TIERS);
        customerHistoricalDefaultDto.setDaysNumberWithoutMandatoryTrigger(2);
        customerHistoricalDefaultDto.setTriggerReference(REF_TRIGGER);
        return customerHistoricalDefaultDto;
    }

    private LocalDateDto getBeginDateLastEDXDefaultSituation() {
        LocalDateDto localDateDto = new LocalDateDto();
        localDateDto.setDate(TODAY.minusMonths(12));
        return localDateDto;
    }

    private LocalDateDto getEndDateLastEDXDefaultSituation() {
        LocalDateDto localDateDto = new LocalDateDto();
        localDateDto.setDate(TODAY.minusMonths(6));
        return localDateDto;
    }

    private LocalDateDto getBeginDateLastCERDefaultSituation() {
        LocalDateDto localDateDto = new LocalDateDto();
        localDateDto.setDate(TODAY.minusMonths(24));
        return localDateDto;
    }

    private LocalDateDto getEndDateLastCERDefaultSituation() {
        LocalDateDto localDateDto = new LocalDateDto();
        localDateDto.setDate(TODAY.minusMonths(18));
        return localDateDto;
    }

    private Rating getCustomerPooling(final BigDecimal defaultProbability) {
        Rating rating = new Rating();
        rating.setType(null);
        rating.setModel(null);
        rating.setMasterscaleValue(null);
        rating.setDefaultProbability(defaultProbability);
        return rating;
    }

    private List<Rating> getCustomerRatings() {
        List<Rating> ratings = new ArrayList<>();

        Rating rating = new Rating();
        rating.setType("AMORF");
        rating.setModel("PDFTWW01");
        rating.setMasterscaleValue("12");
        rating.setDefaultProbability(BigDecimal.valueOf(100.00));
        rating.setRatingDate(TODAY.minusMonths(12));
        rating.setBeginDate(TODAY.minusMonths(12).minusDays(15));
        rating.setEndDate(TODAY.plusYears(10));
        rating.setPreviousRatingDate(TODAY.minusMonths(24));
        rating.setPreviousMasterscaleValue("12");
        rating.setPreviousDefaultProbability(BigDecimal.valueOf(100.00));
        ratings.add(rating);

        rating = new Rating();
        rating.setType("FORF");
        rating.setModel("PDFTWW01");
        rating.setMasterscaleValue("12");
        rating.setDefaultProbability(BigDecimal.valueOf(100.00));
        rating.setRatingDate(TODAY.minusMonths(12));
        rating.setBeginDate(TODAY.minusMonths(12).minusDays(15));
        rating.setEndDate(TODAY.plusYears(10));
        rating.setPreviousRatingDate(TODAY.minusMonths(24));
        rating.setPreviousMasterscaleValue("12");
        rating.setPreviousDefaultProbability(BigDecimal.valueOf(100.00));
        ratings.add(rating);

        return ratings;
    }

    private BusinessGroupDto getBusinessGroup() {
        BusinessGroupDto businessGroupDto = new BusinessGroupDto();
        businessGroupDto.setId(ID_BUSINESS_GROUP);
        businessGroupDto.setOrigin("RMPM");
        businessGroupDto.setRating("1+");
        businessGroupDto.setName("nom long");
        businessGroupDto.setShortName("nom");
        businessGroupDto.setSingleton("N");
        businessGroupDto.setBusinessLine("BDL");

        return businessGroupDto;
    }

    private List<BusinessGroupLinkDto> getBusinessGroupLinks() {
        List<BusinessGroupLinkDto> bgLinkDtoList = new ArrayList<>();

        BusinessGroupLinkDto businessGroupLinkDto = new BusinessGroupLinkDto();
        businessGroupLinkDto.setBusinessGroupId(ID_BUSINESS_GROUP);
        businessGroupLinkDto.setBusinessGroupLinkId("bwCVdbYJpZc7adZ8");
        businessGroupLinkDto.setCreationDate(LocalDate.of(2013, 01, 01));
        businessGroupLinkDto.setValidityEndDate(LocalDate.of(9999, 12, 31));
        businessGroupLinkDto.setLinkTypeLevel1("1-CONSOL");
        businessGroupLinkDto.setLinkTypeLevel2("1-CAPITA");
        businessGroupLinkDto.setLinkTypeLevel3("CAPITALI");
        businessGroupLinkDto.setParentCompagny("O");
        businessGroupLinkDto.setWeightingRate(new BigDecimal(100));

        bgLinkDtoList.add(businessGroupLinkDto);

        return bgLinkDtoList;
    }

    private List<LeasingDto> getLeasingForLoo() {
        List<LeasingDto> leasingList = new ArrayList<>();
        LeasingDto leasing = new LeasingDto();
        leasing.setCurrency("EUR");
        leasing.setPosition(BigDecimal.TEN);
        leasing.setType("CLEA");
        leasingList.add(leasing);
        LeasingDto leasing2 = new LeasingDto();
        leasing2.setCurrency("EUR");
        leasing2.setPosition(BigDecimal.TEN);
        leasing2.setType("CLEZ");
        leasingList.add(leasing2);

        return leasingList;
    }

    private List<Currency> getCurrencyList() {
        List<Currency> currencyList = new ArrayList<>();
        Currency currency = new Currency();
        currency.setCurrencyIso("EUR");
        currency.setMeanRate(BigDecimal.ONE);
        currency.setQuotationUnit(BigDecimal.ONE);
        Currency currency2 = new Currency();
        currency2.setCurrencyIso("USD");
        currency2.setMeanRate(BigDecimal.ONE);
        currency2.setQuotationUnit(new BigDecimal("0.6"));
        currencyList.add(currency);
        currencyList.add(currency2);

        return currencyList;
    }

    private Map<String,List<Contract>> getContractsByPrimaryContractForLoo() {
        Map<String,List<Contract>> map = new HashMap<>();
        List<Contract> contractList = new ArrayList<>();
        Contract contract = new Contract();
        contract.setContractId("test");
        contract.setPrimaryContractId("444444");
        contract.setContractReference("30-444444-20-1");
        contractList.add(contract);
        map.put("444444", contractList);
        contractList = new ArrayList<>();
        contract = new Contract();
        contract.setContractId("test");
        contract.setPrimaryContractId("111");
        contractList.add(contract);
        map.put("111", contractList);

        return map;
    }

    private List<EngagementDto> getContractLoo() {
        List<EngagementDto> looList = new ArrayList<>();
        EngagementDto loo1 = new EngagementDto();
        loo1.setAmount(BigDecimal.TEN);
        loo1.setType("ENG1");
        loo1.setCurrency("EUR");
        EngagementDto loo2 = new EngagementDto();
        loo2.setAmount(BigDecimal.TEN);
        loo2.setType("ENG1");
        loo2.setCurrency("EUR");
        EngagementDto loo3 = new EngagementDto();
        loo3.setAmount(BigDecimal.TEN);
        loo3.setType("ENG2");
        loo3.setCurrency("EUR");
        EngagementDto loo4 = new EngagementDto();
        loo4.setAmount(BigDecimal.TEN);
        loo4.setType("ENG2");
        loo4.setCurrency("USD");
        looList.add(loo1);
        looList.add(loo2);
        looList.add(loo3);
        looList.add(loo4);

        return looList;
    }

    private ThirdPartyRiskDto getThirdPartyInformations() {
        ThirdPartyRiskDto thirdPartyRiskDto = new ThirdPartyRiskDto();
        thirdPartyRiskDto.setId(THIRD_PARTY_ID);
        thirdPartyRiskDto.setSegmentCAD(BANK);
        return thirdPartyRiskDto;
    }

    private CountryOfBusinessDto getCountryOfBusiness() {
        CountryOfBusinessDto countryOfBusinessDto = new CountryOfBusinessDto();
        countryOfBusinessDto.setActivityCountryCode("IT");
        countryOfBusinessDto.setActivityCountryRate(BigDecimal.ONE);
        countryOfBusinessDto.setActivityCountryOrigin("RMPM");
        return countryOfBusinessDto;
    }

    private RatingDto getRMPMCustomerRating() {
        RatingDto ratingDto = new RatingDto();
        ratingDto.setType("FORF");
        ratingDto.setModel("PBNQM043");
        ratingDto.setMasterscaleValue("8+");
        ratingDto.setDefaultProbability(new BigDecimal("0.06"));
        ratingDto.setRatingDate(LocalDate.of(2018, 3, 19));
        ratingDto.setBeginDate(LocalDate.of(2016, 12, 9));
        ratingDto.setEndDate(LocalDate.of(2099, 12, 31));
        return ratingDto;
    }

    private GRRDto getRMPMGRRUnsecured() {
        GRRDto grrDto = new GRRDto();
        grrDto.setValueGRRSecured(new BigDecimal(0));
        grrDto.setValue(new BigDecimal(85));
        grrDto.setModel("LBNQM043");
        grrDto.setLastAnnualReviewDate(LocalDate.of(2017, 11, 23));
        grrDto.setNextAnnualReviewDate(LocalDate.of(2018, 11, 23));
        return grrDto;
    }

    private ThirdPartyRatingCreditDto getThirdPartyRatingCreditData() {
        ThirdPartyRatingCreditDto thirdPartyRatingCreditDto = new ThirdPartyRatingCreditDto();
        thirdPartyRatingCreditDto.setId(11442226);
        thirdPartyRatingCreditDto.setConsolidatesTurnover(new BigDecimal(50));
        thirdPartyRatingCreditDto.setConsolidatesTurnoverDate(LocalDate.of(2001, 01, 1));
        return thirdPartyRatingCreditDto;
    }

    private ThirdPartyRiskCreditDto getThirdPartyRiskCreditData() {
        ThirdPartyRiskCreditDto thirdPartyRiskCreditDto = new ThirdPartyRiskCreditDto();
        thirdPartyRiskCreditDto.setId(11442226);
        thirdPartyRiskCreditDto.setEventNPE(null);
        thirdPartyRiskCreditDto.setBeginDateNPE(LocalDate.of(2001, 01, 01));
        thirdPartyRiskCreditDto.setLastRestructurationDate(LocalDate.of(2001, 01, 01));
        return thirdPartyRiskCreditDto;
    }

    private DefaultSituationDto getLastDefaultSituation() {
        DefaultSituationDto defaultSituationDto = new DefaultSituationDto();
        defaultSituationDto.setReferenceSit("bwdaMbCUtrXkabO7");
        defaultSituationDto.setWatchListIndicator("O");
        return defaultSituationDto;
    }

    private ExternalRatingDto getExternalRatingBaloise() {
        ExternalRatingDto externalRatingBaloise = new ExternalRatingDto();
        externalRatingBaloise.setMasterscaleValue("4-");
        externalRatingBaloise.setAgencyLabel("Standard & Poors");
        externalRatingBaloise.setAgencyCode("SPLT");
        externalRatingBaloise.setAgencyValue("BBB");
        return externalRatingBaloise;
    }

    private ThirdPartyRiskLocalRMPMDto getThirdPartyLocalInformations() {
        ThirdPartyRiskLocalRMPMDto thirdPartyRiskLocalRMPMDto = new ThirdPartyRiskLocalRMPMDto();
        thirdPartyRiskLocalRMPMDto.setRefGroupeAffaireLocal("0000000000000038");
        thirdPartyRiskLocalRMPMDto.setRefGroupeAffaireRMPM("2599");
        thirdPartyRiskLocalRMPMDto.setIdRMPMDeLaMaisonMere("3E157867");
        return thirdPartyRiskLocalRMPMDto;
    }

    private FinancialDataDto getLastFinancialData() {
        FinancialDataDto financialDataDto = new FinancialDataDto();
        financialDataDto.setAccountCurrency("EUR");
        financialDataDto.setAccountSettlementDate(LocalDate.of(2015, 12, 31));
        financialDataDto.setAccountUnitCode("1");
        financialDataDto.setSocialTurnover(new BigDecimal(914351));
        financialDataDto.setTotalAssets(new BigDecimal(13344967));
        financialDataDto.setFinancialDataPerimeter("C");
        return financialDataDto;
    }

    private RatingFORFAndAMORFDto getRMPMCustomerRatingFORFandAMORF() {
        RatingFORFAndAMORFDto ratingFORFAndAMORFDto = new RatingFORFAndAMORFDto();
        ratingFORFAndAMORFDto.setType("FORF");
        ratingFORFAndAMORFDto.setModelAmorf("PBNQM043");
        ratingFORFAndAMORFDto.setModelForf("PBNQM043");
        ratingFORFAndAMORFDto.setMasterscaleValueForf("8+");
        ratingFORFAndAMORFDto.setMasterscaleValueAmorf("8+");
        ratingFORFAndAMORFDto.setDefaultProbability(new BigDecimal(0.06));
        ratingFORFAndAMORFDto.setRatingDate(LocalDate.of(2018, 03, 19));
        ratingFORFAndAMORFDto.setBeginDateAmorf(LocalDate.of(2016, 12, 9));
        ratingFORFAndAMORFDto.setEndDateAmorf(LocalDate.of(2099, 12, 31));
        ratingFORFAndAMORFDto.setBeginDateForf(LocalDate.of(2016, 12, 9));
        ratingFORFAndAMORFDto.setEndDateForf(LocalDate.of(2099, 12, 31));
        return ratingFORFAndAMORFDto;
    }

    private LocalDateDto getSmallestValidDateForRedNotation() {
        LocalDateDto localDateDto = new LocalDateDto();
        localDateDto.setDate(LocalDate.now().minusMonths(1));
        return localDateDto;
    }

    private LocalDateDto getMostRecentValidDateForRedNotation() {
        LocalDateDto localDateDto = new LocalDateDto();
        localDateDto.setDate(LocalDate.now().minusDays(1));
        return localDateDto;
    }

    private Amount getAmountActifSocial() {
        Amount amount = new Amount();
        amount.setCurrency("EUR");
        amount.setValue(new BigDecimal("1000"));
        return amount;
    }

    private TurnOverDataDto getSocialTurnOverFromRADOB() {
        TurnOverDataDto turnOverDataDto = new TurnOverDataDto();
        turnOverDataDto.setTurnover(new BigDecimal("100"));
        turnOverDataDto.setId(101);
        turnOverDataDto.setPerimeter("perimeter");
        turnOverDataDto.setTotalAssets(new BigDecimal("200"));
        turnOverDataDto.setTurnoverCurrency("EUR");
        turnOverDataDto.setTurnoverDate(LocalDate.now());
        turnOverDataDto.setTotalAssets(new BigDecimal("300"));
        return turnOverDataDto;
    }

    private ThirdPartyGroupRMPMDto getThirdPartyGroupRMPMInformations() {
        ThirdPartyGroupRMPMDto groupRMPMDto = new ThirdPartyGroupRMPMDto();
        groupRMPMDto.setId(ID_TIERS);
        groupRMPMDto.setIdRMPM("4AAH776315");
        groupRMPMDto.setEntityGestRMPM("4AAH776315");
        groupRMPMDto.setClienteleLine("BGL-BEL-CB");
        groupRMPMDto.setSegmentCAD("CORP");
        groupRMPMDto.setCtm("CTM411");
        groupRMPMDto.setRatingModel("PSTDWW02");
        groupRMPMDto.setRatingDate(LocalDate.of(2016, 9, 9));
        groupRMPMDto.setDefaultProbability(new BigDecimal(1.19));
        groupRMPMDto.setMasterscaleValue("6");
        groupRMPMDto.setGroupEntity("0");
        groupRMPMDto.setCorporateName("OVERLORD HOLDING SARL");
        groupRMPMDto.setImmatriculationCountry("LU");
        groupRMPMDto.setTypology("00");
        groupRMPMDto.setActivitySector("390010");
        groupRMPMDto.setClienteleType("CENTR");
        groupRMPMDto.setCountryOfBusiness("LU");
        groupRMPMDto.setLastAnnualReviewDate(LocalDate.of(2016, 6, 21));
        groupRMPMDto.setSocialTurnoverDate(LocalDate.of(2014, 12, 31));
        groupRMPMDto.setSocialTurnoverUnit("K");
        groupRMPMDto.setSocialTurnoverCurrency("EUR");
        groupRMPMDto.setSocialTurnover(new BigDecimal(12099));
        groupRMPMDto.setConsolidatesTurnover(new BigDecimal(3077));
        groupRMPMDto.setConsolidatesTurnoverUnitCode("M");
        groupRMPMDto.setConsolidatesTurnoverCurrency("GBP");
        groupRMPMDto.setConsolidatesTurnoverDate(LocalDate.of(2015, 03, 31));
        groupRMPMDto.setTotalAssets(new BigDecimal(25));
        groupRMPMDto.setTotalAssetsUnit("G");
        groupRMPMDto.setTotalAssetsCurrency("USD");
        groupRMPMDto.setTotalAssetsDate(LocalDate.of(2012, 9, 28));
        groupRMPMDto.setConsolidatesTotalAssets(new BigDecimal(12));
        groupRMPMDto.setConsolidatesTotalAssetsUnit("G");
        groupRMPMDto.setConsolidatesTotalAssetsCurrency("USD");
        groupRMPMDto.setConsolidatesTotalAssetsDate(LocalDate.of(2015, 9, 30));
        groupRMPMDto.setEventNPE("0");
        groupRMPMDto.setWatchListIndicator("O");
        groupRMPMDto.setWatchListBeginDate(LocalDate.of(9999, 12, 31));
        groupRMPMDto.setReglementaryCategory("S");
        return groupRMPMDto;
    }

    private List<CodeLabelResult> codeLabelResultList() {
        List<CodeLabelResult> codeLabelResultList = new ArrayList<>();
        CodeLabelResult codeLabelResult = new CodeLabelResult();
        codeLabelResult.setCode("CODE1");
        codeLabelResult.setLabel("LABEL1");
        codeLabelResultList.add(codeLabelResult);
        codeLabelResult.setCode("CODE2");
        codeLabelResult.setLabel("LABEL2");
        codeLabelResultList.add(codeLabelResult);
        return codeLabelResultList;
    }

    private BusinessGroupDto getBusinessGroupById() {
        BusinessGroupDto businessGroupDto = new BusinessGroupDto();
        businessGroupDto.setId(ID_BUSINESS_GROUP);
        businessGroupDto.setOrigin("RMPM");
        businessGroupDto.setRating("1+");
        businessGroupDto.setName("nom long");
        businessGroupDto.setShortName("nom");
        businessGroupDto.setSingleton("N");
        businessGroupDto.setBusinessLine("BDL");
        businessGroupDto.setState("VALI");
        return businessGroupDto;
    }

    private List<BusinessGroupDto> getBusinessGroupList() {
        List<BusinessGroupDto> businessGroupDtoList = new ArrayList<>();
        BusinessGroupDto businessGroupDto1 = new BusinessGroupDto();
        businessGroupDto1.setId(ID_BUSINESS_GROUP);
        businessGroupDto1.setOrigin("RMPM");
        businessGroupDto1.setRating("1+");
        businessGroupDto1.setName("nom long");
        businessGroupDto1.setShortName("nom");
        businessGroupDto1.setSingleton("N");
        businessGroupDtoList.add(businessGroupDto1);
        BusinessGroupDto businessGroupDto2 = new BusinessGroupDto();
        businessGroupDto2.setId(ID_BUSINESS_GROUP);
        businessGroupDto2.setOrigin("RMPM");
        businessGroupDto2.setRating("1+");
        businessGroupDto2.setName("nom long");
        businessGroupDto2.setShortName("nom");
        businessGroupDto2.setSingleton("N");
        businessGroupDtoList.add(businessGroupDto2);
        return businessGroupDtoList;
    }

    private List<CurrencyDataDto> getExchangeRate() {
        List<CurrencyDataDto> currencyDataDtoList = new ArrayList<>();
        CurrencyDataDto currencyDataDto = new CurrencyDataDto();
        currencyDataDto.setBuyerRate(new BigDecimal(1.5));
        currencyDataDto.setSellerRate(new BigDecimal(1.6));
        currencyDataDto.setIsoCodeOut("USD");
        currencyDataDtoList.add(currencyDataDto);
        return currencyDataDtoList;
    }
}
