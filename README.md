# Usage Events Go Client

This is the Go client for the BillAgent Usage Events API.

## Installation

```bash
go get github.com/billagent/usage-events-go
```

## Usage

```go
package main

import (
    "context"
    "fmt"
    "time"
    
    "github.com/billagent/usage-events-go"
)

func main() {
    // Configure the API client
    config := usageevents.NewConfiguration()
    config.Host = "https://api.billagent.ai"
    config.APIKey = "your-api-key-here"
    
    // Create the API instance
    api := usageevents.NewAPIClient(config)
    
    // Process a usage event
    usageEvent := usageevents.V1IntakeUsageEventRequest{
        SkuId: "your-sku-id",
        ContractUuid: "your-contract-uuid",
        EventTime: time.Now(),
    }
    
    response, _, err := api.UsageEventsAPI.IntakeUsageEvent(context.Background()).V1IntakeUsageEventRequest(usageEvent).Execute()
    if err != nil {
        panic(err)
    }
    
    fmt.Printf("Term matches: %+v
", response.TermMatches)
}
```

## API Reference

### UsageEventsAPI

#### `IntakeUsageEvent(ctx context.Context)`

Processes a usage event and returns matched terms.

**Parameters:**
- `ctx`: Context for the request
- `body`: The usage event data

**Returns:**
- `V1IntakeUsageEventResponse`: Response containing term matches and errors

## Authentication

This client uses API key authentication. Get your API key from the BillAgent dashboard.

## License

Copyright 2025 BillAgent.ai Inc.
