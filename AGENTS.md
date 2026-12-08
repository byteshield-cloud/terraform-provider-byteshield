# ByteShield Terraform Provider - Project Documentation

## Project Overview

This is a Terraform Provider for ByteShield Security CDN (SCDN) and DNS services, implemented in Go using the Terraform Plugin SDK v2. The provider enables infrastructure-as-code management of ByteShield's security acceleration and DNS services.

## Technology Stack

- **Language**: Go 1.24+
- **Terraform SDK**: terraform-plugin-sdk/v2 v2.38.1
- **ByteShield SDK**: golang.api.sdk.v5
- **Testing**: stretchr/testify

## Directory Structure

```
terraform-provider-byteshield/
├── main.go                    # Provider entry point
├── go.mod                     # Go module definition
├── Makefile                   # Build and development commands
├── src/
│   ├── provider.go            # Provider definition, resources/data sources registration
│   ├── connectivity/          # API client implementations
│   │   ├── client.go          # ByteShieldClient main client
│   │   └── scdn_client.go     # ScdnClient for SCDN API calls
│   ├── helper/                # Utility functions
│   └── services/
│       ├── scdn/              # SCDN service modules
│       │   ├── service.go     # Base ScdnService
│       │   ├── endpoints.go   # API endpoints constants
│       │   ├── domain/        # Domain management
│       │   ├── cert/          # Certificate management
│       │   ├── cache/         # Cache rules configuration
│       │   ├── cache_operate/ # Cache purge/preheat operations
│       │   ├── template/      # Rule templates
│       │   ├── security_protect/ # Security protection templates
│       │   ├── origin_group/  # Origin server groups
│       │   ├── network_speed/ # Bandwidth rate limiting
│       │   ├── log_download/  # Log download tasks
│       │   ├── ip/            # User IP management
│       │   └── domain_group/  # Domain grouping
│       └── sdns/              # SDNS service modules
│           ├── domain/        # DNS domain management
│           ├── domain_group/  # DNS domain grouping
│           └── record/        # DNS record management
├── examples/                  # Terraform configuration examples
│   └── scdn/                  # SCDN examples by module
├── website/                   # Documentation files
│   └── docs/                  # Generated documentation
└── gendoc/                    # Documentation generator tool
```

## Architecture Patterns

### Service Layer Pattern

Each module follows a three-layer architecture:

```go
// 1. Types Layer (*_types.go) - API request/response structures
type DomainCreateRequest struct {
    Domain        string   `json:"domain"`
    GroupID       int      `json:"group_id,omitempty"`
    // ...
}

// 2. Service Layer (*_service.go) - API calls
func (s *ScdnService) CreateDomain(req DomainCreateRequest) (*DomainCreateResponse, error) {
    // API call implementation
}

// 3. Resource/Data Source (resource_*.go, data_*.go) - Terraform schema
func ResourceByteShieldScdnDomain() *schema.Resource {
    return &schema.Resource{
        Create: resourceScdnDomainCreate,
        Read:   resourceScdnDomainRead,
        // ...
    }
}
```

### Module Registration Pattern

Each module exports its resources and data sources via functions:

```go
// In src/services/scdn/domain/domain.go
func Resources() map[string]*schema.Resource {
    return map[string]*schema.Resource{
        "byteshield_scdn_domain": ResourceByteShieldScdnDomain(),
        // ...
    }
}

func DataSources() map[string]*schema.Resource {
    return map[string]*schema.Resource{
        "byteshield_scdn_domain": DataSourceByteShieldScdnDomain(),
        // ...
    }
}
```

### Client Initialization

The provider uses lazy initialization with `sync.Once`:

```go
func (c *ByteShieldClient) ScdnClient() (*ScdnClient, error) {
    c.scdnClientOnce.Do(func() {
        c.scdnClient = NewScdnClient(endpoint, accessKey, secretKey, timeout)
    })
    return c.scdnClient, c.scdnClientErr
}
```

## Naming Conventions

### Resource Names

Format: `byteshield_<service>_<module>_<resource>`

Examples:
- `byteshield_scdn_domain` - SCDN domain resource
- `byteshield_scdn_cache_rule` - SCDN cache rule
- `byteshield_scdn_security_protection_template` - Security protection template

### Data Source Names

Format: `byteshield_<service>_<module>_<entity>`

Examples:
- `byteshield_scdn_domains` - List domains
- `byteshield_scdn_cache_rules` - List cache rules
- `byteshield_scdn_certificate` - Get certificate

### Code Files

| File Pattern | Purpose |
|-------------|---------|
| `resource_*.go` | Terraform resource implementation |
| `data_*.go` | Terraform data source implementation |
| `*_service.go` | API service methods |
| `*_types.go` | Request/response type definitions |
| `*_test.go` | Unit and integration tests |

## Resource Implementation Guidelines

### Standard Resource Structure

```go
func ResourceByteShieldScdnExample() *schema.Resource {
    return &schema.Resource{
        Create: resourceCreate,     // Required
        Read:   resourceRead,       // Required
        Update: resourceUpdate,     // Optional (if resource is updatable)
        Delete: resourceDelete,     // Required

        Importer: &schema.ResourceImporter{
            StateContext: schema.ImportStatePassthroughContext,
        },

        Schema: map[string]*schema.Schema{
            "field_name": {
                Type:        schema.TypeString,
                Required:    true,  // or Optional
                Description: "Field description",
            },
            "computed_field": {
                Type:        schema.TypeString,
                Computed:    true,
                Description: "Computed field",
            },
        },
    }
}
```

### Error Handling Pattern

Use provider-level error utilities:

```go
import "github.com/byteshield-cloud/terraform-provider-byteshield/src/provider"

// Check for specific error types
if provider.IsNotFoundError(err) {
    d.SetId("")
    return nil
}

if provider.IsRateLimitError(err) {
    return fmt.Errorf("rate limited, please retry: %w", err)
}

// Format errors consistently
return fmt.Errorf("operation failed: %w", err)
```

### Resource State Management

```go
// Always set the resource ID in Create
d.SetId(strconv.Itoa(response.Data.ID))

// Clear ID in Delete
d.SetId("")

// Handle not found in Read
if notFound {
    d.SetId("")
    return nil
}
```

### Import Implementation

```go
func resourceImport(ctx context.Context, d *schema.ResourceData, m interface{}) ([]*schema.ResourceData, error) {
    // Support importing by ID or name
    importID := d.Id()
    
    // Parse ID and fetch resource
    // ...
    
    return []*schema.ResourceData{d}, nil
}
```

## Testing Guidelines

### Test Structure

```go
func TestScdnService_Operation(t *testing.T) {
    // Skip integration tests without credentials
    if !isIntegrationTest() {
        t.Skip("Skipping integration test: set BYTESHIELD_ACCESS_KEY and BYTESHIELD_SECRET_KEY")
    }

    client := createTestClient(t)
    service := NewScdnService(client)
    
    // Test implementation
}
```

### Test Commands

```bash
# Run all tests
make test

# Run acceptance tests
make testacc TF_ACC=1

# Run specific test
go test ./src/services/scdn/... -run TestScdnService_CreateDomain
```

## API Request Patterns

### Service Layer API Calls

```go
func (s *ScdnService) callSCDNAPI(ctx context.Context, method, endpoint string, 
    reqData interface{}, responseData interface{}) error {
    
    scdnClient, err := s.client.ScdnClient()
    if err != nil {
        return fmt.Errorf("failed to get SCDN client: %w", err)
    }

    // Prepare and execute request
    // ...
}
```

### Common Endpoints

Endpoints are defined in `src/services/scdn/endpoints.go`:

```go
const (
    DomainAPI           = "/api/v5/domains"
    CertificateAPI      = "/api/v5/certificates"
    CacheRuleAPI        = "/api/v5/cache/rules"
    // ...
)
```

## Common Development Tasks

### Adding a New Resource

1. Create types in `*_types.go`:
   ```go
   type ExampleCreateRequest struct {
       Name string `json:"name"`
   }
   ```

2. Implement service methods in `*_service.go`:
   ```go
   func (s *ScdnService) CreateExample(req ExampleCreateRequest) (*ExampleResponse, error) {
       // Implementation
   }
   ```

3. Create resource file `resource_en_scdn_example.go`:
   ```go
   func ResourceByteShieldScdnExample() *schema.Resource {
       // Resource definition
   }
   ```

4. Register in module's `Resources()` function

5. Create example in `examples/scdn/<module>/`

6. Generate documentation: `make doc`

### Adding a New Data Source

1. Follow similar pattern to resources
2. Use `Read` function only (no Create/Update/Delete)
3. Register in module's `DataSources()` function

### Building and Testing

```bash
# Build provider
make build

# Format code
make fmt

# Run linter
make lint

# Generate documentation
make doc

# Run all checks before commit
make ready
```

## Documentation Standards

### Example Structure

```
examples/scdn/<module>/<operation>/
├── main.tf              # Main Terraform configuration
├── terraform.tfvars.example  # Variable values template
└── README.md            # Example documentation
```

### Resource Documentation

Generated automatically in `website/docs/` using the gendoc tool.

## Provider Configuration

```hcl
provider "byteshield" {
  access_key = var.access_key  # Required, or BYTESHIELD_ACCESS_KEY env var
  secret_key = var.secret_key  # Required, or BYTESHIELD_SECRET_KEY env var
  endpoint   = var.endpoint    # Required, or BYTESHIELD_ENDPOINT env var
  region     = var.region      # Optional
}
```

## Available Resources and Data Sources

### SCDN Resources

| Category | Resources | Data Sources |
|----------|-----------|--------------|
| Domain | `byteshield_scdn_domain`, `byteshield_scdn_origin`, `byteshield_scdn_cert_binding` | `byteshield_scdn_domain`, `byteshield_scdn_domains`, `byteshield_scdn_origin` |
| Certificate | `byteshield_scdn_certificate`, `byteshield_scdn_certificate_apply` | `byteshield_scdn_certificate`, `byteshield_scdn_certificates` |
| Cache | `byteshield_scdn_cache_rule` | `byteshield_scdn_cache_rules`, `byteshield_scdn_cache_global_config` |
| Security | `byteshield_scdn_security_protection_template` | `byteshield_scdn_security_protection_template` |
| Template | `byteshield_scdn_rule_template` | `byteshield_scdn_rule_template` |

### SDNS Resources

| Category | Resources | Data Sources |
|----------|-----------|--------------|
| Domain | `byteshield_sdns_domain` | `byteshield_sdns_domain` |
| Record | `byteshield_sdns_record` | `byteshield_sdns_record` |
| Group | `byteshield_sdns_domain_group` | `byteshield_sdns_domain_group` |

## Important Notes

1. **Idempotency**: Ensure Read operations return consistent state for the same resource
2. **Sorting**: Sort lists (origins, records) for state stability
3. **Error Wrapping**: Use `fmt.Errorf("context: %w", err)` for error chaining
4. **Logging**: Use `log.Printf("[INFO/DEBUG/WARN]")` for operation logging
5. **Timeout**: Default API timeout is 30 seconds
6. **Import Support**: Most resources support `terraform import`

## Makefile Commands Reference

| Command | Description |
|---------|-------------|
| `make build` | Build and install provider |
| `make test` | Run unit tests |
| `make testacc` | Run acceptance tests |
| `make fmt` | Format code with gofmt and goimports |
| `make lint` | Run golangci-lint |
| `make doc` | Generate documentation |
| `make ready` | Format and document before commit |
| `make website-server` | Start local docs server |
