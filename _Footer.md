package lu.bgl.art.main.server.matrix.roles;

import static org.hamcrest.Matchers.*;
import static org.junit.Assert.*;
import static org.mockito.Mockito.*;

import java.lang.annotation.Annotation;
import java.lang.reflect.Method;
import java.util.*;

import org.aopalliance.intercept.MethodInvocation;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.mockito.*;
import org.mockito.junit.MockitoJUnitRunner;

// Imports métier supposés — ajuste s'ils diffèrent dans ton projet
// import lu.bgl.art.main.dto.matrix.MatrixInputParameters;
// import lu.bgl.art.main.dto.matrix.MatrixRole;
// import lu.bgl.art.main.server.matrix.roles.RoleApprovalService;
// import lu.bgl.art.main.server.matrix.roles.RoleFilter;
// import lu.bgl.art.main.server.matrix.roles.RoleMatrix;

@RunWith(MockitoJUnitRunner.class)
public class RoleTellerAdviceTest {

    @Mock private RoleApprovalService rolesMatrix;          // service injecté
    @Mock private MethodInvocation invocation;              // AOP call
    @Mock private MatrixInputParameters params;             // paramètres matrices

    private RoleTellerAdvice advice;

    // --- Cible factice pour porter les annotations utilisées par advice.invoke() ---
    // On ne les invoque pas réellement : MethodInvocation.proceed() est mocké.
    public static class AnnotatedTarget {
        @RoleFilter(undesiredRoles = { "R1", "R3" })
        public List<String> roleFilterAnnotated() { return null; }

        @RoleMatrix
        public List<String> roleMatrixAnnotated(MatrixInputParameters p) { return null; }
    }

    @Before
    public void setUp() {
        advice = new RoleTellerAdvice();
        advice.setRolesMatrix(rolesMatrix);
    }

    // ---------------------------
    // getRoles(List<MatrixRole>, idTiers)
    // ---------------------------

    @Test
    public void getRoles_returnsAll_whenIdIsMinusOne() {
        List<MatrixRole> input = Arrays.asList(
                role(1, "0001", false, false, "0010"),
                role(2, "0002", true,  false, "0075"),
                role(1, "0003", false, false, "0100")
        );

        List<MatrixRole> out = advice.getRoles(input, -1);
        assertThat(out, hasSize(3));
    }

    @Test
    public void getRoles_filtersByIdTiers() {
        List<MatrixRole> input = Arrays.asList(
                role(1, "0001", false, false, "0010"),
                role(2, "0002", true,  false, "0075"),
                role(1, "0003", false, false, "0100")
        );

        List<MatrixRole> out = advice.getRoles(input, 1);
        assertThat(out, hasSize(2));
        assertThat(out, everyItem(hasProperty("idTiers", is(1))));
    }

    // ---------------------------
    // invoke(...) avec @RoleFilter  -> filtre les rôles "indésirables"
    // ---------------------------

    @Test
    public void invoke_appliesRoleFilter_andRemovesUndesiredEntries() throws Throwable {
        // 1) méthode annotée @RoleFilter
        Method m = AnnotatedTarget.class.getMethod("roleFilterAnnotated");
        when(invocation.getMethod()).thenReturn(m);

        // 2) la méthode "proceed" renvoie la valeur initiale
        List<String> returned = new ArrayList<>(Arrays.asList("R1", "R2", "R3", "R4"));
        when(invocation.proceed()).thenReturn(returned);

        // 3) pas d'arguments pour ce cas
        when(invocation.getArguments()).thenReturn(new Object[0]);

        @SuppressWarnings("unchecked")
        List<String> out = (List<String>) advice.invoke(invocation);

        // "R1" et "R3" sont dans undesiredRoles -> supprimés
        assertThat(out, contains("R2", "R4"));
    }

    // ---------------------------
    // invoke(...) avec @RoleMatrix -> applique la matrice via params + RoleApprovalService
    // ---------------------------

    @Test
    public void invoke_appliesRoleMatrix_andFiltersForbiddenRoleCodes() throws Throwable {
        // 1) méthode annotée @RoleMatrix
        Method m = AnnotatedTarget.class.getMethod("roleMatrixAnnotated", MatrixInputParameters.class);
        when(invocation.getMethod()).thenReturn(m);

        // 2) proceed() renvoie la liste de codes rôle “candidats” (input)
        List<String> inputRoleCodes = new ArrayList<>(Arrays.asList("0010", "0011", "0013"));
        when(invocation.proceed()).thenReturn(inputRoleCodes);

        // 3) arguments de la méthode : params
        when(invocation.getArguments()).thenReturn(new Object[] { params });

        // --- Contexte côté params/newRole ---
        MatrixRole newRole = role(123, "XXXX", true, false, "0075"); // CP moral pour l’exemple
        when(params.getNewRole()).thenReturn(newRole);
        when(params.getPrimCtrRoles()).thenReturn(new ArrayList<MatrixRole>(Arrays.asList(
                role(123, "0001", true, false, "0075") // rôle existant déclenchant des règles
        )));
        when(params.getTiersRoles()).thenReturn(Collections.<MatrixRole>emptyList());
        when(params.getIsCPMoral()).thenReturn(Boolean.TRUE);
        when(params.getCompleteRelationType()).thenReturn("001-INDIV"); // substring(0,3) = "001"

        // --- Politique de la matrice : forcer un refus sur au moins un code ---
        // Ici, on simule qu’une combinaison CP moral + rôle existant interdit "0013"
        when(rolesMatrix.getApprovalCombiCPPN(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(true);
        // Les autres checks laissent passer
        when(rolesMatrix.getApprovalCumulPPSameCP(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCumulLPPSameCP(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCombiIndiv(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCombiJoinColl(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);

        @SuppressWarnings("unchecked")
        List<String> out = (List<String>) advice.invoke(invocation);

        // On s’attend à ce qu’au moins un code soit élagué par la matrice (ici "0013")
        assertThat(out, not(hasItem("0013")));
        // Les autres peuvent rester selon les règles
        assertThat(out, hasItems("0010", "0011"));
    }

    // ---------------------------
    // filterRoles(updatedRole, params) — retourne FALSE si refus + TRUE sinon
    // ---------------------------

    @Test
    public void filterRoles_returnsFalse_whenNewRoleIsForbidden() {
        // New role à tester
        MatrixRole newOne = role(12, "0099", true, false, "0075");
        List<MatrixRole> updated = Arrays.asList(newOne);

        // Contexte params
        List<MatrixRole> primCtr = new ArrayList<>(Arrays.asList(
                role(12, "0001", true, false, "0075")
        ));
        when(params.getPrimCtrRoles()).thenReturn(primCtr);
        when(params.getNewRole()).thenReturn(newOne);
        when(params.getIsCPMoral()).thenReturn(Boolean.TRUE);
        when(params.getCompleteRelationType()).thenReturn("001-INDIV");

        // Forcer au moins une règle à l'état "refusé"
        when(rolesMatrix.getApprovalCombiCPPN(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(true);

        Boolean out = advice.filterRoles(updated, params);
        assertEquals(Boolean.FALSE, out);
        // et surtout, pas d’ajout dans primCtr
        assertThat(primCtr, hasSize(1));
    }

    @Test
    public void filterRoles_returnsTrue_andAddsNewRole_whenAllowed() {
        MatrixRole newOne = role(12, "0099", false, false, "0010");
        List<MatrixRole> updated = Arrays.asList(newOne);

        List<MatrixRole> primCtr = new ArrayList<>();
        when(params.getPrimCtrRoles()).thenReturn(primCtr);
        when(params.getNewRole()).thenReturn(newOne);
        when(params.getIsCPMoral()).thenReturn(Boolean.FALSE);
        when(params.getCompleteRelationType()).thenReturn("001-INDIV");

        // Toutes les règles -> OK (aucun refus)
        when(rolesMatrix.getApprovalCumulPPSameCP(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCumulLPPSameCP(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCombiCPPN(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCombiIndiv(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);
        when(rolesMatrix.getApprovalCombiJoinColl(any(MatrixRole.class), any(MatrixRole.class))).thenReturn(false);

        Boolean out = advice.filterRoles(updated, params);
        assertEquals(Boolean.TRUE, out);
        assertThat(primCtr, hasSize(1));
        assertThat(primCtr.get(0).getRoleType(), is("0099"));
    }

    // ---------------------------
    // utilitaires
    // ---------------------------

    private static MatrixRole role(int idTiers, String roleCode, boolean moral, boolean death, String juridicalForm) {
        // Ajuste la fluent API du builder si nécessaire dans ton projet.
        return new MatrixRole.Builder(roleCode)
                .idTiers(idTiers)
                .isMoral(moral)
                .isDeath(death)
                .juridicalForm(juridicalForm)
                .build();
    }
}
