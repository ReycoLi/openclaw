# OpenAI-Compatible Provider Cache Control Injection

This fork adds support for injecting Anthropic-style `cache_control` into OpenAI-compatible API requests. This is useful for providers that support prompt caching through the `cache_control` field (like some Claude proxy services).

## Feature Overview

When enabled, the last user message in each request will have `cache_control: { type: "ephemeral" }` injected, which tells compatible providers to cache the conversation context for faster subsequent responses.

## Configuration

Add `injectCacheControl: true` to your model's `params` in `~/.openclaw/openclaw.json`:

```json
{
  "models": {
    "providers": {
      "my-provider": {
        "baseUrl": "https://api.example.com/v1",
        "apiKey": "your-api-key",
        "api": "openai-completions",
        "models": [
          {
            "id": "claude-sonnet-4",
            "name": "Claude Sonnet 4"
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "my-provider/claude-sonnet-4"
      },
      "models": {
        "my-provider/claude-sonnet-4": {
          "params": {
            "injectCacheControl": true
          }
        }
      }
    }
  }
}
```

## How It Works

When `injectCacheControl: true` is set for a model:

1. Before each API request, the `onPayload` hook intercepts the request body
2. It finds the last message with `role: "user"` in the messages array
3. It transforms the content to include `cache_control`:

**Before:**

```json
{
  "role": "user",
  "content": "Hello, world!"
}
```

**After:**

```json
{
  "role": "user",
  "content": [
    {
      "type": "text",
      "text": "Hello, world!",
      "cache_control": { "type": "ephemeral" }
    }
  ]
}
```

## Compatibility Notes

- This feature is designed for OpenAI-compatible APIs that support Anthropic's `cache_control` field
- Providers that don't support this field will simply ignore it (no errors)
- This does NOT affect the official Anthropic provider (which has its own caching mechanism via `cacheRetention`)

## Example: Dashscope (阿里云百炼)

```json
{
  "models": {
    "providers": {
      "dashscope": {
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode/v1",
        "apiKey": "your-dashscope-api-key",
        "api": "openai-completions",
        "models": [{ "id": "qwen-plus", "name": "Qwen Plus" }]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": { "primary": "dashscope/qwen-plus" },
      "models": {
        "dashscope/qwen-plus": {
          "params": {
            "injectCacheControl": true
          }
        }
      }
    }
  }
}
```

## Example: Custom Claude Proxy (idealab)

```json
{
  "models": {
    "providers": {
      "idealab": {
        "baseUrl": "https://your-proxy.example.com/v1",
        "apiKey": "your-api-key",
        "api": "openai-completions",
        "models": [
          { "id": "claude-opus-4-5", "name": "Claude Opus 4.5" },
          { "id": "claude-sonnet-4-6", "name": "Claude Sonnet 4.6" }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": { "primary": "idealab/claude-opus-4-5" },
      "models": {
        "idealab/claude-opus-4-5": {
          "params": { "injectCacheControl": true }
        },
        "idealab/claude-sonnet-4-6": {
          "params": { "injectCacheControl": true }
        }
      }
    }
  }
}
```

## Syncing with Upstream

This fork is based on the official OpenClaw repository. To sync with upstream:

```bash
# Add upstream remote (if not already added)
git remote add upstream https://github.com/openclaw/openclaw.git

# Fetch latest changes
git fetch upstream

# Rebase your branch onto upstream main
git checkout openai-cache
git rebase upstream/main

# Resolve any conflicts, then force push
git push origin openai-cache --force
```

## Source Code

The implementation is in `src/agents/pi-embedded-runner/extra-params.ts`:

- `createConfigurableCacheWrapper()` - Creates the streamFn wrapper that injects cache_control
- `applyExtraParamsToAgent()` - Checks for `injectCacheControl` flag and applies the wrapper

## Related

- [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenClaw Configuration](/gateway/configuration)
