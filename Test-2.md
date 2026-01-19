package lu.bgl.art.main.facade.helper;

import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;
import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;
import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;
import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;
import org.joda.time.LocalDate;
import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.*;

/**
 * Tests unitaires pour DtoScreenFieldInitializer.
 */
public class DtoScreenFieldInitializerTest {

    private DtoScreenFieldInitializer initializer;

    @Before
    public void setUp() {
        initializer = new DtoScreenFieldInitializer();
    }

    @Test
    public void testInitializeConsolidationScreenFields_shouldInitializeAllFields() {
        // Given
        ConsolidationReglementaireDTO dto = createFullyPopulatedDto();

        // When
        initializer.initializeConsolidationScreenFields(dto);

        // Then
        assertMainFieldsInitialized(dto);
        assertAeoiStatusFieldsInitialized(dto.getAeoiStatus());
        assertFatcaSignaletiquePMFieldsInitialized(dto.getFatcaSignaletiquePM());
        assertFatcaUsStatusFieldsInitialized(dto.getFatcaUsStatus());
    }

    @Test
    public void testInitializeConsolidationScreenFields_withNullDates_shouldNotThrowException() {
        // Given
        ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
        dto.setAeoiStatus(new StatutReglementaireDTO());
        dto.setFatcaSignaletiquePM(new FatcaSignaletiquePMDTO());
        dto.setFatcaUsStatus(new FatcaStatusTiersDTO());

        // When
        initializer.initializeConsolidationScreenFields(dto);

        // Then
        assertNull(dto.getEndDateScreen());
        assertNull(dto.getStartDateScreen());
    }

    @Test
    public void testInitializeConsolidationScreenFields_withPartialData_shouldInitializeAvailableFields() {
        // Given
        ConsolidationReglementaireDTO dto = createPartiallyPopulatedDto();

        // When
        initializer.initializeConsolidationScreenFields(dto);

        // Then
        assertNotNull(dto.getStartDateScreen());
        assertNull(dto.getEndDateScreen());
        assertNotNull(dto.getAeoiStatus().getStatusAEOIEntityTypeScreen());
        assertNull(dto.getAeoiStatus().getStatusAEOIEntitySubTypeScreen());
    }

    // ========== Méthodes de vérification ==========

    private void assertMainFieldsInitialized(ConsolidationReglementaireDTO dto) {
        assertEquals(dto.getEndDate(), dto.getEndDateScreen());
        assertEquals(dto.getStartDate(), dto.getStartDateScreen());
    }

    private void assertAeoiStatusFieldsInitialized(StatutReglementaireDTO aeoiStatus) {
        assertEquals(aeoiStatus.getStatusAEOIEntitySubType(), aeoiStatus.getStatusAEOIEntitySubTypeScreen());
        assertEquals(aeoiStatus.getStatusAEOIEntityType(), aeoiStatus.getStatusAEOIEntityTypeScreen());
    }

    private void assertFatcaSignaletiquePMFieldsInitialized(FatcaSignaletiquePMDTO fatcaPm) {
        assertEquals(fatcaPm.getComment(), fatcaPm.getCommentScreen());
        assertEquals(fatcaPm.getControllingPersons(), fatcaPm.getControllingPersonsScreen());
        assertEquals(fatcaPm.getEntityInvest(), fatcaPm.getEntityInvestScreen());
        assertEquals(fatcaPm.getGiin(), fatcaPm.getGiinScreen());
        assertEquals(fatcaPm.getGiinSp(), fatcaPm.getGiinSpScreen());
        assertEquals(fatcaPm.getIsUSResident(), fatcaPm.getIsUSResidentScreen());
        assertEquals(fatcaPm.getSpecificCodeUSA(), fatcaPm.getSpecificCodeUSAScreen());
        assertEquals(fatcaPm.getWaitingGiin(), fatcaPm.getWaitingGiinScreen());
    }

    private void assertFatcaUsStatusFieldsInitialized(FatcaStatusTiersDTO fatcaUsStatus) {
        assertEquals(fatcaUsStatus.getFatcaStatusTiers(), fatcaUsStatus.getFatcaStatusTiersScreen());
        assertEquals(fatcaUsStatus.getStatusFatcaUSEntityType(), fatcaUsStatus.getStatusFatcaUSEntityTypeScreen());
    }

    // ========== Méthodes utilitaires ==========

    private ConsolidationReglementaireDTO createFullyPopulatedDto() {
        ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
        dto.setStartDate(new LocalDate(2024, 1, 1));
        dto.setEndDate(new LocalDate(2024, 12, 31));

        StatutReglementaireDTO aeoiStatus = new StatutReglementaireDTO();
        aeoiStatus.setStatusAEOIEntityType("TYPE1");
        aeoiStatus.setStatusAEOIEntitySubType("SUBTYPE1");
        dto.setAeoiStatus(aeoiStatus);

        FatcaSignaletiquePMDTO fatcaPm = new FatcaSignaletiquePMDTO();
        fatcaPm.setComment("Test Comment");
        fatcaPm.setControllingPersons("CP1");
        fatcaPm.setEntityInvest("INVEST1");
        fatcaPm.setGiin("GIIN123");
        fatcaPm.setGiinSp("GIINSP456");
        fatcaPm.setIsUSResident(Boolean.TRUE);
        fatcaPm.setSpecificCodeUSA("CODE789");
        fatcaPm.setWaitingGiin(Boolean.FALSE);
        dto.setFatcaSignaletiquePM(fatcaPm);

        FatcaStatusTiersDTO fatcaUsStatus = new FatcaStatusTiersDTO();
        fatcaUsStatus.setFatcaStatusTiers("STATUS1");
        fatcaUsStatus.setStatusFatcaUSEntityType("USTYPE1");
        dto.setFatcaUsStatus(fatcaUsStatus);

        return dto;
    }

    private ConsolidationReglementaireDTO createPartiallyPopulatedDto() {
        ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
        dto.setStartDate(new LocalDate(2024, 1, 1));
        // endDate est null

        StatutReglementaireDTO aeoiStatus = new StatutReglementaireDTO();
        aeoiStatus.setStatusAEOIEntityType("TYPE1");
        // statusAEOIEntitySubType est null
        dto.setAeoiStatus(aeoiStatus);

        FatcaSignaletiquePMDTO fatcaPm = new FatcaSignaletiquePMDTO();
        fatcaPm.setComment("Test Comment");
        // Les autres champs sont null
        dto.setFatcaSignaletiquePM(fatcaPm);

        FatcaStatusTiersDTO fatcaUsStatus = new FatcaStatusTiersDTO();
        dto.setFatcaUsStatus(fatcaUsStatus);

        return dto;
    }
}
