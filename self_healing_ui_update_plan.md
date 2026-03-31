# Self-Healing Dashboard UI Update Plan

Based on your requirements, here are the steps to update the SMART-GRID self-healing dashboard UI and the related logic so that restoration is visually clear.

## Requirements Addressed
1. **Hide normal/open tie switches:** Do not show all 5 tie switches permanently.
2. **Show active tie switches:** Show only the tie switch or switches that are actually closed for restoration.
3. **Highlight tie switches:** Display active restoration tie switches clearly in yellow.
4. **Clarify restoration path:** Make it easy to understand how de-energized buses are re-energized through those closed tie switches.

---

## Proposed Code Changes

### 1. Hide Open Tie Switches
**File:** `app/frontend/src/pages/Dashboard.tsx`
**Location:** Inside `buildFlowGraph()`, during the line edge creation loop.
**Change:** Check if an edge is a tie switch and is currently open. If so, effectively skip rendering it.
```typescript
// Replace lines ~560-573
if (isTieSwitch) {
  if (isTieClosed) {
    strokeColor = '#eab308'; // Yellow for active closed tie switches
    animated = true;
    strokeDasharray = undefined;
    strokeWidth = 3;
  } else {
    // Hide open tie switches permanently
    continue; // Skip adding this edge to the graph
  }
} else if (flisrActive) {
  // ... rest of the edge logic
```

### 2. Visualize the Restoration Path
**File:** `app/frontend/src/pages/Dashboard.tsx`
**Location:** Inside `buildFlowGraph()`, in the FLISR restoration edge logic.
**Change:** Change the color of the edges connecting the originally deactivated buses (the "restored zone") from green (`#22c55e`) to the same yellow (`#eab308`) as the tie switch. This draws a clear, continuous yellow path from the tie switch directly to all restored buses.
```typescript
// Replace lines ~608-616
// 6) Edge between two restored buses = YELLOW path tracing from tie switch
else if (flisrRestored) {
  const srcRestored = flisrRestoredBuses.has(srcLower);
  const tgtRestored = flisrRestoredBuses.has(tgtLower);
  if (srcRestored || tgtRestored) {
    strokeColor = '#eab308'; // Match tie switch yellow
    animated = true;
    strokeWidth = 2.5; // Slightly thicker
  }
}
```

### 3. Update the Restored Bus Node Colors
**File:** `app/frontend/src/pages/Dashboard.tsx`
**Location:** Inside `SvgGridNode` functional component.
**Change:** Change the "RESTORED" badge and the node container border/background to yellow/amber. Currently, it's styled as blue. Matching it with the tie switch color highlights exactly which buses were re-energized.
```typescript
// Replace lines ~216-219
} else if (data.isRestoredNode) {
  containerClass = 'bg-amber-900/40 rounded-lg p-1 border-2 border-amber-500';
  iconWrapClass = '';
}

// Replace line ~236
data.isRestoredNode ? 'text-amber-300' :

// Replace lines ~265-267
{/* FLISR restored label */}
{data.isRestoredNode && (
  <div className="text-[8px] font-bold text-amber-500 bg-amber-900/60 px-1 rounded mt-0.5">RESTORED</div>
)}
```

### 4. Backend Response Validation
**File:** `app/backend/api/routes/self_healing.py` / `services/restoration_service.py`
**Note:** The backend currently sends back the `closed_switches` array and the updated grid voltages (`selfHealingGridState.bus_voltages_pu`) as part of the `RestorationResult` and `FLISRResponse`. The frontend already uses this to calculate which buses were restored (`flisrRestoredBuses`).
- No structural JSON changes are strictly required in the backend because all necessary data for visualizing the restored path visually exists. If the user desires a more explicit "Restoration Path Tree" in the backend payload instead of frontend calculation, we can append a `restoration_paths` dictionary to `models/schemas.py -> RestorationResult`. However, the frontend voltage difference calculation precisely fulfills the visual goal without adding computation overhead to the backend API.

--- 

**Awaiting your command to implement these changes into the codebase!**
