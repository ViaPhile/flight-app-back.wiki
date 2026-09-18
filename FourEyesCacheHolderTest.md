`package lu.bgl.art.main.helper; // adaptez au package réel de FourEyesCacheHolder`

`import lu.bgl.art.main.dao.ctg.ArtCtgServiceFacade;`
`import lu.bgl.art.main.dto.ctg.EmployeSER;`
`import lu.bgl.art.main.dto.ctg.FourEyesSMT;`
`import org.junit.Before;`
`import org.junit.Test;`
`import org.junit.runner.RunWith;`
`import org.mockito.Mock;`
`import org.mockito.junit.MockitoJUnitRunner;`

`import java.util.ArrayList;`
`import java.util.List;`

`import static org.junit.Assert.*;`
`import static org.mockito.Mockito.when;`

`@RunWith(MockitoJUnitRunner.class)`
`public class FourEyesCacheHolderTest {`

    `@Mock`
    `private ArtCtgServiceFacade ctgFacade;`

    `private FourEyesCacheHolder holder;`

    `@Before`
    `public void setUp() {`
        `holder = new FourEyesCacheHolder(ctgFacade);`
    `}`

    `@Test`
    `public void initEmployeSER_shouldFillCacheFromFacade() {`
        `List<EmployeSER> employes = new ArrayList<>();`
        `EmployeSER emp1 = new EmployeSER();`
        `emp1.setCodeEmployeSER("EMP001");`
        `employes.add(emp1);`
        `EmployeSER emp2 = new EmployeSER();`
        `emp2.setCodeEmployeSER("EMP002");`
        `employes.add(emp2);`

        `when(ctgFacade.getEmployeSER()).thenReturn(employes);`

        `holder.initEmployeSER();`

        `assertTrue(holder.isEmploye("EMP001"));`
        `assertTrue(holder.isEmploye("EMP002"));`
        `assertFalse(holder.isEmploye("EMP999"));`
    `}`

    `@Test`
    `public void initEmployeSER_shouldKeepPreviousCacheOnCtgError() {`
        `// premier chargement réussi`
        `List<EmployeSER> employes = new ArrayList<>();`
        `EmployeSER emp1 = new EmployeSER();`
        `emp1.setCodeEmployeSER("EMP001");`
        `employes.add(emp1);`
        `when(ctgFacade.getEmployeSER()).thenReturn(employes);`
        `holder.initEmployeSER();`
        `assertTrue(holder.isEmploye("EMP001"));`

        `// deuxième appel en erreur : le cache précédent doit être conservé`
        `// (contrairement à l'ancien comportement statique qui restait à null)`
        `when(ctgFacade.getEmployeSER()).thenThrow(new RuntimeException("CTG error"));`
        `holder.initEmployeSER();`

        `assertTrue("Le cache précédent doit être conservé en cas d'erreur CTG", holder.isEmploye("EMP001"));`
    `}`

    `@Test`
    `public void initFourEyesSMT_shouldFillCacheFromFacade() {`
        `List<FourEyesSMT> list = new ArrayList<>();`
        `FourEyesSMT s1 = new FourEyesSMT();`
        `s1.setIdentifiantFourEyes(111);`
        `list.add(s1);`
        `FourEyesSMT s2 = new FourEyesSMT();`
        `s2.setIdentifiantFourEyes(222);`
        `list.add(s2);`

        `when(ctgFacade.getFourEyesSMT()).thenReturn(list);`

        `holder.initFourEyesSMT();`

        `assertTrue(holder.isFourEyes(111));`
        `assertTrue(holder.isFourEyes(222));`
        `assertFalse(holder.isFourEyes(999));`
    `}`

    `@Test`
    `public void initFourEyesSMT_shouldKeepPreviousCacheOnCtgError() {`
        `List<FourEyesSMT> list = new ArrayList<>();`
        `FourEyesSMT s1 = new FourEyesSMT();`
        `s1.setIdentifiantFourEyes(111);`
        `list.add(s1);`
        `when(ctgFacade.getFourEyesSMT()).thenReturn(list);`
        `holder.initFourEyesSMT();`
        `assertTrue(holder.isFourEyes(111));`

        `when(ctgFacade.getFourEyesSMT()).thenThrow(new RuntimeException("CTG error"));`
        `holder.initFourEyesSMT();`

        `assertTrue("Le cache précédent doit être conservé en cas d'erreur CTG", holder.isFourEyes(111));`
    `}`

    `@Test`
    `public void isEmploye_shouldReturnFalse_whenUserIdIsNull() {`
        `assertFalse(holder.isEmploye(null));`
    `}`

    `@Test`
    `public void isFourEyes_shouldReturnFalse_whenIdIsNull() {`
        `assertFalse(holder.isFourEyes(null));`
    `}`
`}`