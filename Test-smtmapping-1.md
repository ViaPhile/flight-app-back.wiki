package lu.bgl.art.main.facade.helper;

import lu.bgl.art.main.dto.SMTOutput;
import lu.bgl.art.main.dto.SMTOutput.SmtState;
import lu.bgl.art.main.dto.ctg.ConsolidationReglementaireDTO;
import lu.bgl.art.main.dto.ctg.FatcaSignaletiquePMDTO;
import lu.bgl.art.main.dto.ctg.FatcaStatusTiersDTO;
import lu.bgl.art.main.dto.ctg.StatutReglementaireDTO;
import lu.bgl.art.main.facade.ServiceFacadeImpl.ClField;
import org.joda.time.LocalDate;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.Mock;
import org.mockito.runners.MockitoJUnitRunner;

import javax.validation.constraints.Size;
import java.lang.reflect.Field;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import static org.junit.Assert.*;
import static org.mockito.Matchers.any;
import static org.mockito.Matchers.anyBoolean;
import static org.mockito.Matchers.eq;
import static org.mockito.Mockito.*;

/**
 * Tests unitaires pour SmtMappingHelper.
 */
@RunWith(MockitoJUnitRunner.class)
public class SmtMappingHelperTest {

    private SmtMappingHelper helper;
    
    @Mock
    private SmtFieldResolver mockFieldResolver;
    
    private List<String> employeSER;

    @Before
    public void setUp() {
        employeSER = new ArrayList<String>();
        employeSER.add("USER001");
        employeSER.add("USER002");
        
        helper = new SmtMappingHelper(employeSER);
    }

    @Test
    public void testMapSmtToConsolidationDto_withValidSmt_shouldMapSuccessfully() throws Exception {
        // Given
        ConsolidationReglementaireDTO dto = createConsolidationDto();
        List<SMTOutput> smtList = createValidSmtList();
        
        ClField mockClField = createMockClField(ConsolidationReglementaireDTO.class, "reference");
        when(mockFieldResolver.getField(any(String.class), anyBoolean())).thenReturn(mockClField);

        // When
        helper.mapSmtToConsolidationDto(dto, smtList, mockFieldResolver);

        // Then
        verify(mockFieldResolver, atLeastOnce()).getField(any(String.class), eq(Boolean.TRUE));
        assertNotNull(dto);
    }

    @Test
    public void testMapSmtToConsolidationDto_withEmptySmtList_shouldNotThrowException() {
        // Given
        ConsolidationReglementaireDTO dto = createConsolidationDto();
        List<SMTOutput> emptySmtList = new ArrayList<SMTOutput>();

        // When
        helper.mapSmtToConsolidationDto(dto, emptySmtList, mockFieldResolver);

        // Then
        verifyZeroInteractions(mockFieldResolver);
    }

    @Test
    public void testMapSmtToConsolidationDto_withNullSmtList_shouldNotThrowException() {
        // Given
        ConsolidationReglementaireDTO dto = createConsolidationDto();

        // When
        helper.mapSmtToConsolidationDto(dto, null, mockFieldResolver);

        // Then
        verifyZeroInteractions(mockFieldResolver);
    }

    @Test
    public void testMapSmtToDto_withValidatedSmt_shouldSetValidationToTrue() throws Exception {
        // Given
        TestDto dto = new TestDto();
        SMTOutput smt = createSmt("REF001", "ATB001", SmtState.VALI.getCode());
        
        Field field = TestDto.class.getDeclaredField("testField");
        ClField clField = new ClField(TestDto.class, field);
        
        when(mockFieldResolver.getField(eq("ATB001"), eq(Boolean.FALSE))).thenReturn(clField);

        // When
        helper.mapSmtToDto(dto, smt, "ATB001", mockFieldResolver, Boolean.FALSE);

        // Then
        assertTrue(dto.testFieldValidation);
        assertEquals(smt, dto.testFieldTooltip);
    }

    @Test
    public void testMapSmtToDto_withNonValidatedSmt_shouldSetContainsSmtToTrue() throws Exception {
        // Given
        TestDto dto = new TestDto();
        SMTOutput smt = createSmt("REF001", "ATB001", SmtState.ATTE.getCode());
        
        Field field = TestDto.class.getDeclaredField("testField");
        ClField clField = new ClField(TestDto.class, field);
        
        when(mockFieldResolver.getField(eq("ATB001"), eq(Boolean.FALSE))).thenReturn(clField);

        // When
        helper.mapSmtToDto(dto, smt, "ATB001", mockFieldResolver, Boolean.FALSE);

        // Then
        assertFalse(dto.testFieldValidation);
        assertTrue(dto.containsSmt);
    }

    @Test
    public void testMapSmtToDto_withEmployeSER_shouldSetContainsEssentialDataToTrue() throws Exception {
        // Given
        TestDto dto = new TestDto();
        SMTOutput smt = createSmt("REF001", "ATB001", SmtState.VALI.getCode());
        smt.setUtilisateurSer("USER001"); // Utilisateur SER
        
        Field field = TestDto.class.getDeclaredField("testField");
        ClField clField = new ClField(TestDto.class, field);
        
        when(mockFieldResolver.getField(eq("ATB001"), eq(Boolean.FALSE))).thenReturn(clField);

        // When
        helper.mapSmtToDto(dto, smt, "ATB001", mockFieldResolver, Boolean.FALSE);

        // Then
        assertTrue(dto.containsEssentialData);
    }

    @Test
    public void testMapSmtToDto_withNonMatchingDto_shouldNotMap() throws Exception {
        // Given
        TestDto dto = new TestDto();
        SMTOutput smt = createSmt("REF001", "ATB001", SmtState.VALI.getCode());
        
        // ClField pour une classe différente
        Field field = AnotherDto.class.getDeclaredField("anotherField");
        ClField clField = new ClField(AnotherDto.class, field);
        
        when(mockFieldResolver.getField(eq("ATB001"), eq(Boolean.FALSE))).thenReturn(clField);

        // When
        helper.mapSmtToDto(dto, smt, "ATB001", mockFieldResolver, Boolean.FALSE);

        // Then
        assertNull(dto.testFieldTooltip); // Pas de mapping effectué
    }

    @Test
    public void testCastSmtValue_withString_shouldReturnString() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("stringField");
        String value = "Test Value";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertTrue(result instanceof String);
        assertEquals("Test Value", result);
    }

    @Test
    public void testCastSmtValue_withStringTooLong_shouldTruncate() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("stringFieldWithSize");
        String value = "This is a very long string that exceeds the maximum length";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertTrue(result instanceof String);
        assertEquals(10, ((String) result).length());
    }

    @Test
    public void testCastSmtValue_withDatasetNull_shouldReturnNull() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("stringField");
        String value = "0000";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertNull(result);
    }

    @Test
    public void testCastSmtValue_withBoolean_shouldReturnBoolean() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("booleanField");
        String value = "true";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertTrue(result instanceof Boolean);
        assertTrue((Boolean) result);
    }

    @Test
    public void testCastSmtValue_withInteger_shouldReturnInteger() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("integerField");
        String value = "42";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertTrue(result instanceof Integer);
        assertEquals(42, ((Integer) result).intValue());
    }

    @Test
    public void testCastSmtValue_withLocalDate_shouldReturnLocalDate() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("dateField");
        String value = "15.01.2024";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertTrue(result instanceof LocalDate);
        LocalDate date = (LocalDate) result;
        assertEquals(2024, date.getYear());
        assertEquals(1, date.getMonthOfYear());
        assertEquals(15, date.getDayOfMonth());
    }

    @Test
    public void testCastSmtValue_withLocalDateISO_shouldReturnLocalDate() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("dateField");
        String value = "2024-01-15";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertTrue(result instanceof LocalDate);
        LocalDate date = (LocalDate) result;
        assertEquals(2024, date.getYear());
        assertEquals(1, date.getMonthOfYear());
        assertEquals(15, date.getDayOfMonth());
    }

    @Test
    public void testCastSmtValue_withInvalidDate_shouldReturnNull() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("dateField");
        String value = "01.01.0001";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertNull(result);
    }

    @Test
    public void testCastSmtValue_withEmptyDate_shouldReturnNull() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("dateField");
        String value = "";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertNull(result);
    }

    @Test
    public void testCastSmtValue_withNullValue_shouldReturnNull() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("stringField");

        // When
        Object result = helper.castSmtValue(null, field);

        // Then
        assertNull(result);
    }

    @Test
    public void testCastSmtValue_withInvalidInteger_shouldReturnNull() throws Exception {
        // Given
        Field field = TestDto.class.getDeclaredField("integerField");
        String value = "not_a_number";

        // When
        Object result = helper.castSmtValue(value, field);

        // Then
        assertNull(result);
    }

    // ========== Méthodes utilitaires ==========

    private ConsolidationReglementaireDTO createConsolidationDto() {
        ConsolidationReglementaireDTO dto = new ConsolidationReglementaireDTO();
        dto.setReference("REF001");
        
        StatutReglementaireDTO aeoiStatus = new StatutReglementaireDTO();
        aeoiStatus.setReference("AEOI001");
        dto.setAeoiStatus(aeoiStatus);
        
        FatcaSignaletiquePMDTO fatcaPm = new FatcaSignaletiquePMDTO();
        fatcaPm.setReference("FATCA001");
        dto.setFatcaSignaletiquePM(fatcaPm);
        
        FatcaStatusTiersDTO fatcaUs = new FatcaStatusTiersDTO();
        fatcaUs.setReference("FATCAUS001");
        dto.setFatcaUsStatus(fatcaUs);
        
        return dto;
    }

    private List<SMTOutput> createValidSmtList() {
        List<SMTOutput> smtList = new ArrayList<SMTOutput>();
        smtList.add(createSmt("REF001", "ATB001", SmtState.VALI.getCode()));
        smtList.add(createSmt("REF001", "ATB002", SmtState.ATTE.getCode()));
        return smtList;
    }

    private SMTOutput createSmt(String refTech, String refAtb, String codeEtat) {
        SMTOutput smt = new SMTOutput();
        smt.setReferenceTechniqueSMT(refTech);
        smt.setReferenceAttributSMT(refAtb);
        smt.setCodeEtatSMT(codeEtat);
        smt.setLibelleAncienneValeurSMT("Old Value");
        smt.setUtilisateurSer("USER999");
        return smt;
    }

    private ClField createMockClField(Class<?> clazz, String fieldName) throws NoSuchFieldException {
        Field field = clazz.getDeclaredField(fieldName);
        return new ClField(clazz, field);
    }

    // ========== Classes de test ==========

    /**
     * DTO de test avec tous les champs nécessaires pour les tests.
     */
    public static class TestDto {
        private String testField;
        private String testFieldModified;
        private Boolean testFieldValidation = Boolean.FALSE;
        private SMTOutput testFieldTooltip;
        
        private String stringField;
        
        @Size(max = 10)
        private String stringFieldWithSize;
        
        private Boolean booleanField;
        private Integer integerField;
        private LocalDate dateField;
        
        private Boolean containsSmt = Boolean.FALSE;
        private Boolean containsEssentialData = Boolean.FALSE;

        // Getters et setters
        public String getTestField() {
            return testField;
        }

        public void setTestField(String testField) {
            this.testField = testField;
        }

        public String getTestFieldModified() {
            return testFieldModified;
        }

        public void setTestFieldModified(String testFieldModified) {
            this.testFieldModified = testFieldModified;
        }

        public Boolean getTestFieldValidation() {
            return testFieldValidation;
        }

        public void setTestFieldValidation(Boolean testFieldValidation) {
            this.testFieldValidation = testFieldValidation;
        }

        public SMTOutput getTestFieldTooltip() {
            return testFieldTooltip;
        }

        public void setTestFieldTooltip(SMTOutput testFieldTooltip) {
            this.testFieldTooltip = testFieldTooltip;
        }

        public Boolean getContainsSmt() {
            return containsSmt;
        }

        public void setContainsSmt(Boolean containsSmt) {
            this.containsSmt = containsSmt;
        }

        public Boolean getContainsEssentialData() {
            return containsEssentialData;
        }

        public void setContainsEssentialData(Boolean containsEssentialData) {
            this.containsEssentialData = containsEssentialData;
        }
    }

    public static class AnotherDto {
        private String anotherField;
        private String anotherFieldModified;
        private Boolean anotherFieldValidation = Boolean.FALSE;
        private SMTOutput anotherFieldTooltip;
    }
}
