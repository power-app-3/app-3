# Release System 422 Error Analysis

## Issue Summary

When attempting to create a new release in the Auto-Labeling App, the system returns a **422 Unprocessable Entity** error. This occurs when clicking the "Create Release" button after configuring a release with transformations (rotation, resize, brightness, and shear).

## Root Cause Analysis

After investigating the code, I've identified a mismatch between the frontend request payload and the backend API expectations:

### Frontend Request (ReleaseSection.jsx)
```javascript
// Frontend sends this payload
const releaseData = {
  name: releaseConfig.name,
  dataset_ids: releaseConfig.selectedDatasets,
  transformations: transformations,
  multiplier: releaseConfig.multiplier,
  target_split: { train: 70, val: 20, test: 10 },
  preserve_annotations: releaseConfig.preserveAnnotations,
  task_type: releaseConfig.taskType || 'object_detection',
  export_format: releaseConfig.exportFormat || 'yolo_detection',
  project_id: projectId || 'gevis'
};
```

### Backend Expectation (releases.py)
```python
# Backend expects this model
class ReleaseCreate(BaseModel):
    version_name: str  # ❌ Mismatch: frontend sends "name", backend expects "version_name"
    dataset_ids: List[str]
    description: Optional[str] = ""
    transformations: List[dict] = []
    multiplier: int = 1
    preserve_annotations: bool = True
    export_format: str = "YOLO"
    task_type: Optional[str] = "object_detection"
    include_images: bool = True
    include_annotations: bool = True
    verified_only: bool = False
```

### Key Discrepancies:
1. **Field Name Mismatch**: Frontend sends `name` but backend expects `version_name`
2. **Additional Fields**: Frontend sends fields not defined in the backend model:
   - `target_split`
   - `project_id`
3. **Missing Fields**: Frontend doesn't send some fields the backend model defines:
   - `description`
   - `include_images`
   - `include_annotations`
   - `verified_only`

## Solution

To fix this issue, we need to align the frontend request with the backend expectations. Here are the recommended changes:

### Option 1: Update Frontend Request
```javascript
// Updated frontend payload
const releaseData = {
  version_name: releaseConfig.name,  // ✅ Changed from "name" to "version_name"
  dataset_ids: releaseConfig.selectedDatasets,
  transformations: transformations,
  multiplier: releaseConfig.multiplier,
  description: "",  // ✅ Added missing field
  preserve_annotations: releaseConfig.preserveAnnotations,
  task_type: releaseConfig.taskType || 'object_detection',
  export_format: releaseConfig.exportFormat || 'yolo_detection',
  include_images: true,  // ✅ Added missing field
  include_annotations: true,  // ✅ Added missing field
  verified_only: false  // ✅ Added missing field
  // ✅ Removed "target_split" and "project_id" which aren't expected by backend
};
```

### Option 2: Update Backend Model
```python
# Updated backend model
class ReleaseCreate(BaseModel):
    name: str  # ✅ Changed from "version_name" to "name"
    dataset_ids: List[str]
    description: Optional[str] = ""
    transformations: List[dict] = []
    multiplier: int = 1
    preserve_annotations: bool = True
    export_format: str = "YOLO"
    task_type: Optional[str] = "object_detection"
    include_images: bool = True
    include_annotations: bool = True
    verified_only: bool = False
    target_split: Optional[Dict[str, int]] = None  # ✅ Added to match frontend
    project_id: Optional[str] = None  # ✅ Added to match frontend
```

## Recommended Approach

Since the frontend is already sending the correct data structure for the application logic, I recommend updating the backend model to match the frontend expectations. This approach is less disruptive because:

1. The frontend is already using the correct field names for the UI
2. The backend can easily adapt to the frontend's structure
3. It maintains backward compatibility with any existing API clients

## Implementation Plan

1. Update the `ReleaseCreate` model in `backend/api/routes/releases.py` to match the frontend payload
2. Ensure the create_release function properly handles the updated model fields
3. Test the release creation process to verify the fix works
4. Document the API contract for future reference

## Additional Observations

1. The error occurs silently in the UI with just a "Failed to create release" message
2. Better error handling with specific validation messages would improve the developer experience
3. The API documentation should be updated to reflect the expected payload structure
4. Consider adding OpenAPI/Swagger documentation to prevent future mismatches