package lu.bgl.art.main.facade;

import lu.bgl.art.main.dao.ctg.ArtCtgServiceFacade;
import lu.bgl.art.main.dto.ctg.EmployeSER;
import lu.bgl.art.main.dto.ctg.FourEyesSMT;
import org.apache.commons.collections.CollectionUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.Collections;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

/**
 * Détient les caches "employés SER" et "SMT 4 yeux", rechargés périodiquement.
 * Remplace les anciens champs statiques de ServiceFacadeImpl : bean Spring
 * singleton (une seule instance en mémoire, comme avant), mais les champs sont
 * d'instance et volatile pour garantir la visibilité entre threads lors du rechargement.
 */
@Component
public class FourEyesCacheHolder {

    private static final Logger LOGGER = LoggerFactory.getLogger(FourEyesCacheHolder.class);
    private static final String ERROR_USERS_SER = "Une erreur est survenue lors de l'initialisation des employés SER.";
    private static final String ERROR_4EYES = "Une erreur est survenue lors de l'initialisation des employes SER.";

    private final ArtCtgServiceFacade ctgFacade;

    private volatile Set<String> employeSER = Collections.emptySet();
    private volatile List<Integer> fourEyesSMT = Collections.emptyList();

    public FourEyesCacheHolder(ArtCtgServiceFacade ctgFacade) {
        this.ctgFacade = ctgFacade;
    }

    public void initEmployeSER() {
        try {
            List<EmployeSER> empl = ctgFacade.getEmployeSER();
            Set<String> newSet = new HashSet<>();

            if (CollectionUtils.isNotEmpty(empl)) {
                for (EmployeSER aEmployeSER : empl) {
                    newSet.add(aEmployeSER.getCodeEmployeSER());
                }
            }
            // Affectation de référence atomique + volatile = visible immédiatement par tous les threads
            employeSER = newSet;
        } catch (Exception e) {
            LOGGER.error(ERROR_USERS_SER, e);
        }
    }

    public void initFourEyesSMT() {
        try {
            List<FourEyesSMT> identifiant = ctgFacade.getFourEyesSMT();
            List<Integer> newList = new ArrayList<>();

            if (CollectionUtils.isNotEmpty(identifiant)) {
                for (FourEyesSMT aIdentifiant : identifiant) {
                    newList.add(aIdentifiant.getIdentifiantFourEyes());
                }
            }
            fourEyesSMT = newList;
        } catch (Exception e) {
            LOGGER.error(ERROR_4EYES, e);
        }
    }

    public boolean isEmploye(String userId) {
        return userId != null && employeSER.contains(userId);
    }

    public boolean isFourEyes(Integer id) {
        return id != null && fourEyesSMT.contains(id);
    }

    public boolean isEmployeCacheEmpty() {
        return employeSER.isEmpty();
    }

    public boolean isFourEyesCacheEmpty() {
        return fourEyesSMT.isEmpty();
    }
}