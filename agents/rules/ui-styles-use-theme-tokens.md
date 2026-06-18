---
title: Styles Use Theme Tokens
impact: HIGH
impactDescription: Keeps visual design consistent across screens and Storybook
tags: ui, styling, theme, react
---

## Styles Use Theme Tokens

**Impact: HIGH (Keeps visual design consistent across screens and Storybook)**

Use project theme tokens for colors, spacing, radii, typography, shadows, and state styling. Do not introduce visual values outside the theme. If a needed value is missing, add or adjust the theme token first instead of hardcoding the value in a component.

**Incorrect (feature hardcodes literals):**

```tsx
const styles = StyleSheet.create({
  title: {
    color: '#111111',
    fontSize: 19,
    marginTop: 17,
  },
});
```

**Correct (component composes theme values):**

```tsx
export function GoalTitle({ children }: GoalTitleProps) {
  const theme = useTheme();

  return (
    <Text
      style={[
        styles.title,
        theme.typography.title,
        { color: theme.colors.text.primary, marginTop: theme.spacing.md },
      ]}
    >
      {children}
    </Text>
  );
}

const styles = StyleSheet.create({
  title: {
    flexShrink: 1,
  },
});
```

Key rules:

- Use `StyleSheet.create` for stable style objects.
- Use theme tokens for every visual value: colors, spacing, radii, typography, shadows, borders, opacity, and state styles.
- Do not hardcode color hex values, magic spacing numbers, font sizes, radii, or opacity values in feature/component styles.
- Add missing visual values to the theme before using them.
- Compose styles with arrays when values depend on props or theme.
- Do not rely on color alone for selected, complete, error, or disabled state.
