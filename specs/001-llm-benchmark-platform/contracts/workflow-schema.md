# Workflow Graph JSON Schema

**Purpose**: Define the JSON schema for workflow graph definitions used by the Workflow Orchestrator.

## Overview

Workflows are defined as directed graphs where:
- **Nodes (States)** represent actions to perform
- **Edges (Transitions)** represent conditional or unconditional transitions between states
- Execution starts at `initial_state_id` and proceeds through transitions until a final state

## JSON Schema

### Root Workflow Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["name", "states", "transitions", "initial_state_id"],
  "properties": {
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 255,
      "description": "Unique workflow name"
    },
    "description": {
      "type": "string",
      "maxLength": 2000,
      "description": "Human-readable workflow description"
    },
    "version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+\\.\\d+$",
      "description": "Semantic version (e.g., 1.0.0)"
    },
    "states": {
      "type": "array",
      "minItems": 1,
      "items": { "$ref": "#/definitions/WorkflowState" },
      "description": "List of workflow states"
    },
    "transitions": {
      "type": "array",
      "items": { "$ref": "#/definitions/WorkflowTransition" },
      "description": "List of state transitions"
    },
    "initial_state_id": {
      "type": "string",
      "format": "uuid",
      "description": "ID of the starting state"
    },
    "max_transitions": {
      "type": "integer",
      "minimum": 1,
      "maximum": 1000,
      "default": 100,
      "description": "Maximum transitions to prevent infinite loops"
    },
    "timeout_seconds": {
      "type": "integer",
      "minimum": 1,
      "maximum": 3600,
      "default": 300,
      "description": "Maximum workflow execution time"
    },
    "metadata": {
      "type": "object",
      "description": "Additional workflow metadata"
    }
  }
}
```

### WorkflowState Definition

```json
{
  "definitions": {
    "WorkflowState": {
      "type": "object",
      "required": ["id", "name", "state_type", "action_config"],
      "properties": {
        "id": {
          "type": "string",
          "format": "uuid",
          "description": "Unique state identifier"
        },
        "name": {
          "type": "string",
          "minLength": 1,
          "maxLength": 255,
          "description": "Human-readable state name"
        },
        "state_type": {
          "type": "string",
          "enum": [
            "llm_query",
            "document_retrieval",
            "external_api",
            "conditional_branch",
            "final"
          ],
          "description": "Type of action this state performs"
        },
        "action_config": {
          "oneOf": [
            { "$ref": "#/definitions/LLMQueryConfig" },
            { "$ref": "#/definitions/DocumentRetrievalConfig" },
            { "$ref": "#/definitions/ExternalAPIConfig" },
            { "$ref": "#/definitions/ConditionalBranchConfig" },
            { "$ref": "#/definitions/FinalStateConfig" }
          ],
          "description": "Configuration specific to state_type"
        },
        "is_final": {
          "type": "boolean",
          "default": false,
          "description": "Whether this is a terminal state"
        },
        "timeout_seconds": {
          "type": "integer",
          "minimum": 1,
          "maximum": 300,
          "description": "State-specific timeout override"
        }
      }
    }
  }
}
```

### WorkflowTransition Definition

```json
{
  "definitions": {
    "WorkflowTransition": {
      "type": "object",
      "required": ["from_state_id", "to_state_id"],
      "properties": {
        "from_state_id": {
          "type": "string",
          "format": "uuid",
          "description": "Source state ID"
        },
        "to_state_id": {
          "type": "string",
          "format": "uuid",
          "description": "Destination state ID"
        },
        "condition_type": {
          "type": "string",
          "enum": ["always", "json_path", "custom"],
          "default": "always",
          "description": "Type of condition for this transition"
        },
        "condition_expr": {
          "type": "string",
          "description": "Condition expression (required if condition_type != always)"
        },
        "priority": {
          "type": "integer",
          "minimum": 0,
          "default": 0,
          "description": "Higher priority transitions evaluated first"
        }
      }
    }
  }
}
```

## State Type Configurations

### LLMQueryConfig

Configuration for `state_type: llm_query`

```json
{
  "definitions": {
    "LLMQueryConfig": {
      "type": "object",
      "required": ["prompt_template"],
      "properties": {
        "prompt_template": {
          "type": "string",
          "description": "Prompt template with {{variable}} placeholders"
        },
        "system_prompt": {
          "type": "string",
          "description": "System prompt for LLM"
        },
        "temperature": {
          "type": "number",
          "minimum": 0,
          "maximum": 2,
          "default": 0.7
        },
        "max_tokens": {
          "type": "integer",
          "minimum": 1,
          "maximum": 4096,
          "default": 1024
        },
        "context_from_states": {
          "type": "array",
          "items": { "type": "string" },
          "description": "State IDs whose results to include as context"
        }
      }
    }
  }
}
```

**Example**:
```json
{
  "prompt_template": "Analyze the following customer data and provide recommendations:\n\n{{customer_data}}",
  "system_prompt": "You are a helpful business analyst.",
  "temperature": 0.3,
  "max_tokens": 500
}
```

### DocumentRetrievalConfig

Configuration for `state_type: document_retrieval`

```json
{
  "definitions": {
    "DocumentRetrievalConfig": {
      "type": "object",
      "required": ["query_template"],
      "properties": {
        "query_template": {
          "type": "string",
          "description": "Query template with {{variable}} placeholders"
        },
        "document_ids": {
          "type": "array",
          "items": { "type": "string", "format": "uuid" },
          "description": "Specific documents to search (optional)"
        },
        "top_k": {
          "type": "integer",
          "minimum": 1,
          "maximum": 20,
          "default": 5,
          "description": "Number of chunks to retrieve"
        },
        "similarity_threshold": {
          "type": "number",
          "minimum": 0,
          "maximum": 1,
          "default": 0.7,
          "description": "Minimum similarity score"
        }
      }
    }
  }
}
```

**Example**:
```json
{
  "query_template": "{{user_query}}",
  "top_k": 3,
  "similarity_threshold": 0.75
}
```

### ExternalAPIConfig

Configuration for `state_type: external_api`

```json
{
  "definitions": {
    "ExternalAPIConfig": {
      "type": "object",
      "required": ["url", "method"],
      "properties": {
        "url": {
          "type": "string",
          "format": "uri-template",
          "description": "API endpoint URL (supports {{variable}} substitution)"
        },
        "method": {
          "type": "string",
          "enum": ["GET", "POST", "PUT", "PATCH", "DELETE"]
        },
        "headers": {
          "type": "object",
          "additionalProperties": { "type": "string" },
          "description": "HTTP headers (supports {{variable}} substitution)"
        },
        "body_template": {
          "type": "string",
          "description": "JSON body template with {{variable}} placeholders"
        },
        "timeout_ms": {
          "type": "integer",
          "minimum": 100,
          "maximum": 30000,
          "default": 5000
        },
        "max_retries": {
          "type": "integer",
          "minimum": 0,
          "maximum": 5,
          "default": 3
        }
      }
    }
  }
}
```

**Example**:
```json
{
  "url": "https://api.example.com/customers/{{customer_id}}/orders",
  "method": "GET",
  "headers": {
    "Authorization": "Bearer {{api_token}}"
  },
  "timeout_ms": 3000,
  "max_retries": 2
}
```

### ConditionalBranchConfig

Configuration for `state_type: conditional_branch`

```json
{
  "definitions": {
    "ConditionalBranchConfig": {
      "type": "object",
      "required": ["branches"],
      "properties": {
        "branches": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "required": ["condition", "next_state_id"],
            "properties": {
              "condition": {
                "type": "string",
                "description": "JSONPath or boolean expression"
              },
              "next_state_id": {
                "type": "string",
                "format": "uuid",
                "description": "State to transition to if condition is true"
              },
              "priority": {
                "type": "integer",
                "default": 0
              }
            }
          }
        },
        "default_next_state_id": {
          "type": "string",
          "format": "uuid",
          "description": "State to transition to if no conditions match"
        }
      }
    }
  }
}
```

**Example**:
```json
{
  "branches": [
    {
      "condition": "$.result.order_count > 10",
      "next_state_id": "high-volume-analysis-state",
      "priority": 1
    },
    {
      "condition": "$.result.order_count > 0",
      "next_state_id": "standard-analysis-state",
      "priority": 0
    }
  ],
  "default_next_state_id": "no-orders-state"
}
```

### FinalStateConfig

Configuration for `state_type: final`

```json
{
  "definitions": {
    "FinalStateConfig": {
      "type": "object",
      "properties": {
        "result_template": {
          "type": "string",
          "description": "Template for final result with {{variable}} placeholders"
        }
      }
    }
  }
}
```

**Example**:
```json
{
  "result_template": "Analysis complete. Recommendations: {{recommendations}}"
}
```

## Variable Substitution

Variables in templates are substituted from the **execution context**, which accumulates results from all previous states.

### Variable Format

- Use `{{variable_name}}` for simple substitution
- Use `{{state_id.field_name}}` to reference specific state results
- Use `{{$.json.path}}` for JSONPath expressions

### Execution Context Structure

```json
{
  "input": {
    "customer_id": "12345",
    "user_query": "Analyze my orders"
  },
  "state_results": {
    "fetch-orders-state": {
      "status_code": 200,
      "body": {
        "orders": [...]
      }
    },
    "analyze-llm-state": {
      "generated_text": "Based on the orders..."
    }
  }
}
```

## Validation Rules

When validating a workflow graph:

1. **State Validation**:
   - All state IDs must be unique
   - `initial_state_id` must reference an existing state
   - At least one state must have `is_final: true`
   - Each state must have valid `action_config` for its `state_type`

2. **Transition Validation**:
   - All `from_state_id` and `to_state_id` must reference existing states
   - No self-loops (from_state_id == to_state_id)
   - Final states should not have outgoing transitions
   - All non-final states must have at least one outgoing transition

3. **Graph Validation**:
   - All states must be reachable from `initial_state_id`
   - All non-final states must have a path to a final state
   - Detect cycles (allowed but must respect `max_transitions`)

4. **Variable Validation**:
   - All template variables should be available in execution context
   - Warn about undefined variables (but don't fail)

## Example Complete Workflow

```json
{
  "name": "customer_analysis_workflow",
  "description": "Fetch customer data and generate recommendations",
  "version": "1.0.0",
  "initial_state_id": "fetch-customer-data",
  "max_transitions": 50,
  "timeout_seconds": 120,
  "states": [
    {
      "id": "fetch-customer-data",
      "name": "Fetch Customer Orders",
      "state_type": "external_api",
      "action_config": {
        "url": "https://api.example.com/customers/{{customer_id}}/orders",
        "method": "GET",
        "headers": {
          "Authorization": "Bearer {{api_token}}"
        },
        "timeout_ms": 5000,
        "max_retries": 3
      }
    },
    {
      "id": "check-order-count",
      "name": "Check Order Count",
      "state_type": "conditional_branch",
      "action_config": {
        "branches": [
          {
            "condition": "$.state_results['fetch-customer-data'].body.orders.length > 0",
            "next_state_id": "analyze-with-llm"
          }
        ],
        "default_next_state_id": "no-orders-final"
      }
    },
    {
      "id": "analyze-with-llm",
      "name": "Analyze Orders with LLM",
      "state_type": "llm_query",
      "action_config": {
        "prompt_template": "Analyze the following customer orders and provide recommendations:\n\n{{state_results['fetch-customer-data'].body.orders}}",
        "system_prompt": "You are a helpful business analyst.",
        "temperature": 0.3,
        "max_tokens": 500
      }
    },
    {
      "id": "analysis-complete",
      "name": "Analysis Complete",
      "state_type": "final",
      "is_final": true,
      "action_config": {
        "result_template": "{{state_results['analyze-with-llm'].generated_text}}"
      }
    },
    {
      "id": "no-orders-final",
      "name": "No Orders Found",
      "state_type": "final",
      "is_final": true,
      "action_config": {
        "result_template": "No orders found for this customer."
      }
    }
  ],
  "transitions": [
    {
      "from_state_id": "fetch-customer-data",
      "to_state_id": "check-order-count",
      "condition_type": "always"
    },
    {
      "from_state_id": "analyze-with-llm",
      "to_state_id": "analysis-complete",
      "condition_type": "always"
    }
  ]
}
```

## Implementation Notes

1. **State Execution**: Each state type requires a specific executor:
   - `llm_query` → LLM Interface service
   - `document_retrieval` → Retrieval Service
   - `external_api` → External Integration service
   - `conditional_branch` → Evaluated in Workflow Orchestrator
   - `final` → Terminates workflow

2. **Context Management**: Execution context should be stored in `workflow_executions.execution_context` (JSONB)

3. **Error Handling**:
   - State failures should be logged in `workflow_executions.execution_log`
   - Retry logic for transient failures (external API, LLM)
   - Circuit breaker for external services

4. **Performance**:
   - Cache workflow definitions in memory
   - Use connection pooling for database access
   - Implement state execution timeouts

## See Also

- [Workflow Orchestrator API](./workflow-orchestrator.yaml)
- [Data Model - Workflows](../data-model.md#15-workflows-table)
