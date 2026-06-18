---
title: Module State Owns Singleton Resources
impact: HIGH
impactDescription: Keeps durable process resources simple without forcing React to own initialization details
tags: architecture, module-state, providers, yagni
---

## Module State Owns Singleton Resources

**Impact: HIGH (Keeps durable process resources simple without forcing React to own initialization details)**

Use module state for singleton resources that should be initialized once per app process, such as the database boot promise. React state should represent UI readiness and errors, not own the resource lifecycle itself.

**Incorrect (React owns the full singleton lifecycle):**

```tsx
export function DatabaseProvider({ children }: Props) {
  const [database, setDatabase] = useState<Database | null>(null);

  useEffect(() => {
    async function boot() {
      const sqlite = await openDatabaseAsync('notch.db');
      const nextDatabase = drizzle(sqlite, { schema });
      await migrate(nextDatabase, migrations);
      setDatabase(nextDatabase);
    }

    void boot();
  }, []);

  return (
    <DatabaseContext.Provider value={database}>
      {children}
    </DatabaseContext.Provider>
  );
}
```

**Correct (module state owns the singleton; React renders readiness):**

```tsx
let databasePromise: Promise<Database> | null = null;

function getDatabase(): Promise<Database> {
  if (!databasePromise) {
    databasePromise = bootDatabase().catch((error: unknown) => {
      databasePromise = null;
      throw error;
    });
  }

  return databasePromise;
}

export function DatabaseProvider({ children }: Props) {
  const [database, setDatabase] = useState<Database | null>(null);
  const [errorMessage, setErrorMessage] = useState<string | null>(null);

  useEffect(() => {
    let isActive = true;

    async function loadDatabase() {
      try {
        const nextDatabase = await getDatabase();
        if (isActive) {
          setDatabase(nextDatabase);
        }
      } catch (error) {
        if (isActive) {
          setErrorMessage(
            error instanceof Error ? error.message : 'Failed to boot.',
          );
        }
      }
    }

    void loadDatabase();

    return () => {
      isActive = false;
    };
  }, []);

  return (
    <DatabaseContext.Provider value={database}>
      {children}
    </DatabaseContext.Provider>
  );
}
```

Key rules:

- Prefer module state for singleton resources that should survive provider remounts within the same app process.
- Use React state for renderable readiness, loading, and error states.
- Clear a module-level boot promise when initialization fails so remounts or retries can attempt boot again.
- Keep this pattern concrete. Do not introduce generic singleton managers, dependency containers, or service registries for one resource.
- Do not use module state for per-screen UI state, user-editable form state, or values that must reset with component lifecycle.
