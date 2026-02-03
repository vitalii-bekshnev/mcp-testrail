# TestRail MCP - Missing Endpoints Implementation Plan

This document outlines the plan to implement all missing TestRail API endpoints in the MCP server.

## Current Status

- **Implemented**: 36 MCP tools (~41% coverage)
- **Missing**: ~52 endpoints (~59% coverage gap)

---

## Implementation Phases

### Phase 1: High Priority - Core Test Case Management
**Goal**: Complete the test case management workflow with essential missing endpoints.

#### 1.1 Case Metadata Endpoints (3 endpoints)
These are critical for creating test cases with correct values.

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_priorities` | GET | Get available priority levels | Small |
| `get_templates/{project_id}` | GET | Get available case templates | Small |
| `get_statuses` | GET | Get test result statuses | Small |

**Implementation Notes**:
- Add to `src/shared/schemas/cases.ts` or create new `priorities.ts`, `templates.ts`, `statuses.ts`
- Simple GET requests with no parameters (except project_id for templates)
- No client-side caching needed initially

**Files to modify**:
- `src/client/api/cases.ts` - Add methods
- `src/server/api/cases.ts` - Register tools
- `src/shared/schemas/cases.ts` - Add schemas

---

#### 1.2 Suite Delete Endpoint (1 endpoint)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `delete_suite/{suite_id}` | POST | Delete a test suite | Small |

**Implementation Notes**:
- Supports `soft=1` parameter to preview deletion impact
- Returns empty response on success

**Files to modify**:
- `src/client/api/suites.ts` - Add `deleteSuite` method
- `src/server/api/suites.ts` - Register `deleteSuite` tool
- `src/shared/schemas/suites.ts` - Add schema

---

#### 1.3 Bulk Delete Cases Tool (1 endpoint)
Already implemented in client, needs MCP tool exposure.

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `delete_cases/{project_id}` | POST | Delete multiple test cases | Small |

**Implementation Notes**:
- Client already has `deleteCases` method
- Just need to expose as MCP tool

**Files to modify**:
- `src/server/api/cases.ts` - Register `deleteCases` tool
- `src/shared/schemas/cases.ts` - Add schema if missing

---

#### 1.4 Run Lifecycle Endpoints (2 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `close_run/{run_id}` | POST | Close/archive a test run | Small |
| `delete_run/{run_id}` | POST | Delete a test run | Small |

**Implementation Notes**:
- `close_run` is important for archiving completed runs
- `delete_run` supports `soft=1` parameter

**Files to modify**:
- `src/client/api/runs.ts` - Add methods
- `src/server/api/runs.ts` - Register tools
- `src/shared/schemas/runs.ts` - Add schemas

---

### Phase 2: High Priority - Shared Steps CRUD
**Goal**: Enable full shared steps management (currently read-only).

#### 2.1 Shared Steps Endpoints (5 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_shared_step/{shared_step_id}` | GET | Get single shared step | Small |
| `add_shared_step/{project_id}` | POST | Create shared step | Medium |
| `update_shared_step/{shared_step_id}` | POST | Update shared step | Medium |
| `delete_shared_step/{shared_step_id}` | POST | Delete shared step | Small |
| `get_shared_step_history/{shared_step_id}` | GET | Get change history | Small |

**Implementation Notes**:
- `add_shared_step` requires `title` and `custom_steps_separated` array
- `delete_shared_step` has `keep_in_cases` parameter (default: true)
- History endpoint requires TestRail 7.3+

**Files to modify**:
- `src/client/api/sharedSteps.ts` - Add all methods
- `src/server/api/sharedSteps.ts` - Register all tools
- `src/shared/schemas/sharedSteps.ts` - Add schemas

---

### Phase 3: Medium Priority - Test Plans Complete CRUD
**Goal**: Complete test plan management capabilities.

#### 3.1 Plan Endpoints (6 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_plan/{plan_id}` | GET | Get single plan details | Small |
| `update_plan/{plan_id}` | POST | Update plan | Medium |
| `close_plan/{plan_id}` | POST | Close/archive plan | Small |
| `delete_plan/{plan_id}` | POST | Delete plan | Small |
| `update_plan_entry/{plan_id}/{entry_id}` | POST | Update plan entry | Medium |
| `delete_plan_entry/{plan_id}/{entry_id}` | POST | Delete plan entry | Small |

**Implementation Notes**:
- `get_plan` returns full plan with entries and runs
- `update_plan` supports partial updates
- Entry operations affect test runs within the plan

**Files to modify**:
- `src/client/api/plans.ts` - Add methods
- `src/server/api/plans.ts` - Register tools
- `src/shared/schemas/plans.ts` - Add schemas

---

### Phase 4: Medium Priority - Attachments API
**Goal**: Enable file attachment management for test cases and results.

#### 4.1 Attachment Endpoints (11 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `add_attachment_to_case/{case_id}` | POST | Attach file to case | Medium |
| `add_attachment_to_result/{result_id}` | POST | Attach file to result | Medium |
| `add_attachment_to_run/{run_id}` | POST | Attach file to run | Medium |
| `add_attachment_to_plan/{plan_id}` | POST | Attach file to plan | Medium |
| `add_attachment_to_plan_entry/{plan_id}/{entry_id}` | POST | Attach to plan entry | Medium |
| `get_attachments_for_case/{case_id}` | GET | List case attachments | Small |
| `get_attachments_for_test/{test_id}` | GET | List test attachments | Small |
| `get_attachments_for_run/{run_id}` | GET | List run attachments | Small |
| `get_attachments_for_plan/{plan_id}` | GET | List plan attachments | Small |
| `get_attachment/{attachment_id}` | GET | Download attachment | Medium |
| `delete_attachment/{attachment_id}` | POST | Delete attachment | Small |

**Implementation Notes**:
- Upload endpoints require `multipart/form-data` content type
- Maximum upload size: 256MB
- `get_attachment` returns binary file data
- Attachment IDs changed format in TestRail 7.1+

**Files to create/modify**:
- `src/client/api/attachments.ts` - NEW FILE
- `src/server/api/attachments.ts` - NEW FILE
- `src/shared/schemas/attachments.ts` - NEW FILE
- `src/client/api/index.ts` - Add AttachmentsClient
- `src/server/api/index.ts` - Register attachment tools

**Special Considerations**:
- Need to handle multipart form data in axios client
- Consider file size limits for MCP tool responses
- Binary data handling for downloads

---

### Phase 5: Medium Priority - Milestones CRUD
**Goal**: Complete milestone management.

#### 5.1 Milestone Endpoints (4 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_milestone/{milestone_id}` | GET | Get single milestone | Small |
| `add_milestone/{project_id}` | POST | Create milestone | Small |
| `update_milestone/{milestone_id}` | POST | Update milestone | Small |
| `delete_milestone/{milestone_id}` | POST | Delete milestone | Small |

**Implementation Notes**:
- Milestones can have parent milestones (sub-milestones)
- `is_completed` and `is_started` are read-only fields

**Files to modify**:
- `src/client/api/milestones.ts` - Add methods
- `src/server/api/milestones.ts` - Register tools
- `src/shared/schemas/milestones.ts` - Add schemas

---

### Phase 6: Low Priority - Configurations API
**Goal**: Enable test configuration management.

#### 6.1 Configuration Endpoints (7 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_configs/{project_id}` | GET | Get configurations | Small |
| `add_config_group/{project_id}` | POST | Create config group | Small |
| `add_config/{config_group_id}` | POST | Add config to group | Small |
| `update_config_group/{config_group_id}` | POST | Update group | Small |
| `update_config/{config_id}` | POST | Update config | Small |
| `delete_config_group/{config_group_id}` | POST | Delete group | Small |
| `delete_config/{config_id}` | POST | Delete config | Small |

**Files to create/modify**:
- `src/client/api/configurations.ts` - NEW FILE
- `src/server/api/configurations.ts` - NEW FILE
- `src/shared/schemas/configurations.ts` - NEW FILE

---

### Phase 7: Low Priority - Additional Results Endpoints
**Goal**: Complete results API coverage.

#### 7.1 Results Endpoints (2 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `add_result/{test_id}` | POST | Add result by test ID | Small |
| `add_results/{run_id}` | POST | Add results by test IDs | Small |

**Implementation Notes**:
- Different from `add_result_for_case` which uses case_id
- Uses test_id from the run instead

**Files to modify**:
- `src/client/api/results.ts` - Add methods
- `src/server/api/results.ts` - Register tools
- `src/shared/schemas/results.ts` - Add schemas

---

### Phase 8: Low Priority - Projects CRUD
**Goal**: Complete project management (currently read-only).

#### 8.1 Project Endpoints (3 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `add_project` | POST | Create project | Small |
| `update_project/{project_id}` | POST | Update project | Small |
| `delete_project/{project_id}` | POST | Delete project | Small |

**Implementation Notes**:
- Requires admin permissions
- `delete_project` is destructive and cannot be undone

**Files to modify**:
- `src/client/api/projects.ts` - Add methods
- `src/server/api/projects.ts` - Register tools
- `src/shared/schemas/projects.ts` - Add schemas

---

### Phase 9: Low Priority - Users API
**Goal**: Enable user information retrieval.

#### 9.1 User Endpoints (3 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_user/{user_id}` | GET | Get user by ID | Small |
| `get_user_by_email` | GET | Get user by email | Small |
| `get_users` | GET | Get all users | Small |

**Files to create/modify**:
- `src/client/api/users.ts` - NEW FILE
- `src/server/api/users.ts` - NEW FILE
- `src/shared/schemas/users.ts` - NEW FILE

---

### Phase 10: Low Priority - Case Fields Management
**Goal**: Enable custom field management.

#### 10.1 Case Field Endpoints (2 endpoints)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `add_case_field` | POST | Create custom field | Medium |
| `delete_case_field/{case_field_id}` | POST | Delete custom field | Small |

**Implementation Notes**:
- Requires admin permissions
- Complex field configuration options

---

### Phase 11: Optional - Enterprise Features

#### 11.1 Case Statuses (Enterprise only)

| Endpoint | Method | Description | Effort |
|----------|--------|-------------|--------|
| `get_case_statuses` | GET | Get case statuses | Small |

**Note**: Requires TestRail Enterprise 7.3+

---

## Implementation Order Summary

| Phase | Priority | Endpoints | Est. Effort |
|-------|----------|-----------|-------------|
| 1 | High | 7 | 1-2 days |
| 2 | High | 5 | 1-2 days |
| 3 | Medium | 6 | 2-3 days |
| 4 | Medium | 11 | 3-4 days |
| 5 | Medium | 4 | 1 day |
| 6 | Low | 7 | 1-2 days |
| 7 | Low | 2 | 0.5 day |
| 8 | Low | 3 | 0.5 day |
| 9 | Low | 3 | 0.5 day |
| 10 | Low | 2 | 1 day |
| 11 | Optional | 1 | 0.5 day |

**Total: ~52 endpoints**

---

## Implementation Checklist Template

For each endpoint, follow this checklist:

- [ ] Add TypeScript interface/type in `src/shared/schemas/`
- [ ] Add Zod validation schema in `src/shared/schemas/`
- [ ] Implement client method in `src/client/api/`
- [ ] Register MCP tool in `src/server/api/`
- [ ] Add unit tests in `test/client/api/`
- [ ] Update documentation if needed
- [ ] Run `npm run format` (Biome)
- [ ] Run `npm test`

---

## Testing Strategy

### Unit Tests
- Mock TestRail API responses
- Test input validation with Zod schemas
- Test error handling

### Integration Tests (Manual)
- Use `npm run debug` to test with MCP Inspector
- Verify against real TestRail instance

---

## Dependencies

```
Phase 1 (Case Metadata, Suite Delete, Run Lifecycle) → No dependencies
Phase 2 (Shared Steps) → No dependencies
Phase 3 (Plans) → No dependencies
Phase 4 (Attachments) → Requires multipart/form-data handling
Phase 5+ → No dependencies
```

---

## Notes

1. **Backward Compatibility**: Some endpoints require specific TestRail versions (noted in descriptions)
2. **Permissions**: Some endpoints require admin permissions
3. **Rate Limits**: TestRail Cloud has rate limits (180-300 req/min)
4. **Error Handling**: Follow existing patterns in codebase
5. **Naming Convention**: Use camelCase for MCP tools, snake_case for API endpoints
