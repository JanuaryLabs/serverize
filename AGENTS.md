### General Rules

- Always ask more questions using AskUserQuestionTool until you have enough context to give an accurate & confident answer.

## Testing

- **Do NOT write tests during feature implementation** unless explicitly asked. Complete the feature first, test later.
- Focus on **integration tests** that test entire flows, not unit tests for individual functions.

### Running Tests

```sh
node --test path/to/package/test/file.test.ts
```

### Test Import Rules

- **Always use package module specifiers** in test files, not relative source paths:

  ```typescript
  // ✅ CORRECT
  import { tables, Sqlite } from '@deepagents/serverize';

  // ❌ WRONG - causes type mismatches
  import { tables } from './index.ts';
  ```

- **Why**: TypeScript treats private class members (`#field`) as unique per class declaration. Mixing imports from built packages and source files creates two incompatible types.
