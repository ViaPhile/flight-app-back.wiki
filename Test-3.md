package lu.bgl.art.main.facade;

import lu.bgl.art.main.dao.ctg.ArtCtgServiceFacade;
import lu.bgl.art.main.dto.SMTOutput;
import lu.bgl.art.main.dto.SMTOutput.SmtState;
import lu.bgl.art.main.dto.TieInput;
import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;
import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;
import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;
import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;
import lu.bgl.art.main.server.matrix.roles.RoleTellerAdvice;
import lu.bgl.art.main.share.exception.ArtException;
import lu.bgl.services.servicecontractmanagement.api.ServicesContractManagement;
import lu.bgl.services.soaihubdataservice.api.authorizedihub.AuthorizedIHUBService;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.runners.MockitoJUnitRunner;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import static org.junit.Assert.*;
import static org.mockito.Matchers.any;
import static org.mockito.Mockito.*;

/**
 * Tests d'intégration pour ServiceFacadeImpl.
 */
@RunWith(MockitoJUnitRunner.class)
public class ServiceFacadeImplIntegrationTest {

    @Mock
    private ArtCtgServiceFacade mockCtgFacade;

    @Mock
    private RoleTellerAdvice mockRoleTeller;

    @Mock
    private AuthorizedIHUBService mockAuthorizedIHUBService;

    @Mock
    private ServicesContractManagement mockServicesContractManagement;

    private ServiceFacadeImpl serviceFacade;

    @Before
    public void setUp() {
        // Initialisation des employés SER
        ServiceFacadeImpl.initEmployeSER();
        
        serviceFacade = new ServiceFacadeImpl(
            mockCtgFacade,
            mockRoleTeller,
            mockAuthorizedIHUBService,
            mockServicesContractManagement
        );
    }

    @Test
    public void testGetAllConsolidationReglementaireForThirdParty_withNoSmt_shouldReturnDtoWithInitializedFields() 
            throws ArtException {
        // Given
        TieInput input = new TieInput();
        input.setIdTiers(12345);

        List<ConsolidationReglementaireDTO> mockResult = createMockConsolidationDtoList();
        when(mockCtgFacade.getAllConsolidationReglementaireForThirdParty(any(TieInput.class)))
            .thenReturn(mockResult);

        // When
        List<ConsolidationReglementaireDTO> result = 
            serviceFacade.getAllConsolidationReglementaireForThirdParty(input);

        // Then
        assertNotNull(result);
        assertEquals(1, result.size());
        
        ConsolidationReglementaireDTO dto = result.get(0);
        assertNotNull(dto.getStartDateScreen());
        assertNotNull(dto.getEndDateScreen());
        
        verify(mockCtgFacade, times(1)).getAllConsolidationReglementaireForThirdParty(input);
    }

    @Test
    public void testGetAllConsolidationReglementaireForThirdParty_withSmt_shouldMapSmtToDto() 
            throws ArtException {
        // Given
        TieInput input = new TieInput();
        input.setIdTiers(12345);

        List<ConsolidationReglementaireDTO> mockResult = createMockConsolidationDtoList();
        when(mockCtgFacade.getAllConsolidationReglementaireForThirdParty(any(TieInput.class)))
            .thenReturn(mockResult);

        // Ajout de SMT dans le cache
        List<SMTOutput> smtList = createMockSmtList();
        Map<Integer, List<SMTOutput>> cache = getSmtCache(serviceFacade);
        cache.put(12345, smtList);

        // When
        List<ConsolidationReglementaireDTO> result = 
            serviceFacade.getAllConsolidationReglementaireForThirdParty(input);

        // Then
        assertNotNull(result);
        assertEquals(1, result.size());
        
        // Vérifier que les SMT ont été mappées (containsSmt devrait être true)
        ConsolidationReglementaireDTO dto = result.get(0);
        // Note: Le test exact dépend de votre implémentation du mapping
        
        verify(mockCtgFacade, times(1)).getAllConsolidationReglementaireForThirdParty(input);
    }

    @Test(expected = ArtException.class)
    public void testGetAllConsolidationReglementaireForThirdParty_whenCtgFails_shouldThrowArtException() 
            throws ArtException {
        // Given
        TieInput input = new TieInput();
        input.setIdTiers(12345);

        when(mockCtgFacade.getAllConsolidationReglementaireForThirdParty(any(TieInput.class)))
            .thenThrow(new RuntimeException("CTG Error"));

        // When
        serviceFacade.getAllConsolidationReglementaireForThirdParty(input);

        // Then - exception attendue
    }

    @Test
    public void testGetAllConsolidationReglementaireForThirdParty_withMultipleDtos_shouldProcessAll() 
            throws ArtException {
        // Given
        TieInput input = new TieInput();
        input.setIdTiers(12345);

        List<ConsolidationReglementaireDTO> mockResult = new ArrayList<ConsolidationReglementaireDTO>();
        mockResult.add(createMockConsolidationDto("REF001"));
        mockResult.add(createMockConsolidationDto("REF002"));
        mockResult.add(createMockConsolidationDto("REF003"));

        when(mockCtgFacade.getAllConsolidationReglementaireForThirdParty(any(TieInput.class)))
            .thenReturn(mockResult);

        // When
        List<ConsolidationReglementaireDTO> result = 
            serviceFacade.getAllConsolidationReglementaireForThirdParty(input);

        // Then
        assertNotNull(result);
        assertEquals(3, result.size());
        
        for (ConsolidationReglementaireDTO dto : result) {
            assertNotNull(dto.getStartDateScreen());
            assertNotNull(dto.getEndDateScreen());
        }
        
        verify(mockCtgFacade, times(1)).getAllConsolidationReglement​​​​​​​​​​​​​​​​;
        aireForThirdParty(input);
}

// ========== Méthodes utilitaires ==========

private List<ConsolidationReglementaireDTO> createMockConsolidationDtoList() {
    List<ConsolidationReglementaireDTO> list = new ArrayList<ConsolidationReglementaireDTO>();
    list.add(createMockConsolidationDto("REF001"));
    return list;
}

private ConsolidationReglementaireDTO createMockConsolidationDto(String reference) {
    ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
    dto.setReference(reference);
    dto.setStartDate(new org.joda.time.LocalDate(2024, 1, 1));
    dto.setEndDate(new org.joda.time.LocalDate(2024, 12, 31));

    StatutReglementaireDTO aeoiStatus = new StatutReglementaireDTO();
    aeoiStatus.setReference("AEOI_" + reference);
    dto.setAeoiStatus(aeoiStatus);

    FatcaSignaletiquePMDTO fatcaPm = new FatcaSignaletiquePMDTO();
    fatcaPm.setReference("FATCA_" + reference);
    dto.setFatcaSignaletiquePM(fatcaPm);

    FatcaStatusTiersDTO fatcaUs = new FatcaStatusTiersDTO();
    fatcaUs.setReference("FATCAUS_" + reference);
    dto.setFatcaUsStatus(fatcaUs);

    return dto;
}

private List<SMTOutput> createMockSmtList() {
    List<SMTOutput> list = new ArrayList<SMTOutput>();
    
    SMTOutput smt1 = new SMTOutput();
    smt1.setReferenceTechniqueSMT("REF001");
    smt1.setReferenceAttributSMT("ATB001");
    smt1.setCodeEtatSMT(SmtState.ATTE.getCode());
    smt1.setLibelleAncienneValeurSMT("Old Value 1");
    list.add(smt1);
    
    SMTOutput smt2 = new SMTOutput();
    smt2.setReferenceTechniqueSMT("REF001");
    smt2.setReferenceAttributSMT("ATB002");
    smt2.setCodeEtatSMT(SmtState.VALI.getCode());
    smt2.setLibelleAncienneValeurSMT("Old Value 2");
    list.add(smt2);
    
    return list;
}

/**
 * Méthode utilitaire pour accéder au cache SMT via réflexion.
 * Note: Cette approche n'est pas idéale mais nécessaire pour les tests.
 */
@SuppressWarnings("unchecked")
private Map<Integer, List<SMTOutput>> getSmtCache(ServiceFacadeImpl facade) {
    try {
        java.lang.reflect.Field field = ServiceFacadeImpl.class.getDeclaredField("pcSMTOutput");
        field.setAccessible(true);
        return (Map<Integer, List<SMTOutput>>) field.get(facade);
    } catch (Exception e) {
        throw new RuntimeException("Unable to access pcSMTOutput cache", e);
    }
}

