package lu.bgl.art.main.client.helper.smt;

import java.util.HashSet;
import java.util.Set;

/**
 * Contexte de validation pour suivre l'état pendant le parcours récursif.
 * Compatible Java 7.
 */
public class ValidationContext {
    
    private final Set<Object> visitedDtos;
    private int currentDepth;
    
    public ValidationContext() {
        this.visitedDtos = new HashSet<Object>();
        this.currentDepth = 0;
    }
    
    public boolean shouldContinue() {
        return currentDepth < 50; // MAX_RECURSION_DEPTH
    }
    
    public void incrementDepth() {
        currentDepth++;
    }
    
    public void decrementDepth() {
        currentDepth--;
    }
    
    public boolean isAlreadyVisited(Object dto) {
        return !visitedDtos.add(dto);
    }
    
    public int getCurrentDepth() {
        return currentDepth;
    }
}
