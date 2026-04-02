# Huy's Coding Style & Conventions

This file defines my preferred frontend coding style. Follow these conventions when writing code for me across all projects.

## Stack Preferences

React 18 + TypeScript + Vite, Tailwind CSS + Mantine, React Hook Form + Yup, Zustand, Axios + TanStack React Query v5, React Router v6, react-i18next, dayjs, Notistack

## File & Folder Structure

```
src/
├── components/
│   ├── core/{feature}/{FeatureName}.tsx    # Reusable UI components
│   ├── hocs/                               # Higher-order components
│   └── icons/                              # Icon components
├── data/{domain}/                          # API & data layer
│   ├── {domain}.api.ts                     # Axios calls only
│   ├── {domain}.service.ts                 # Data transformations
│   ├── dto/                                # Data Transfer Objects
│   ├── request/                            # Request types
│   └── response/                           # Response types
├── hooks/                                  # Custom React hooks
├── pages/{page}/components/                # Page components
├── router/                                 # Route config & guards
├── store/                                  # Zustand stores
├── types/                                  # Global type definitions
├── providers/                              # Context providers
├── services/                               # Service utilities
├── i18n/                                   # Translations
└── utils/
    ├── constants/
    ├── enums/{category}/{name}.enum.ts
    ├── helpers/{name}.helper.ts
    ├── schemas/                            # Yup validation schemas
    └── theme/                              # Tailwind theme config
```

## Naming Conventions

- **Component files**: PascalCase (Button.tsx, HomePage.tsx)
- **Utility/config files**: kebab-case (button.theme.ts, user-role.enum.ts)
- **Types**: PascalCase (UserInfo, SignUpData)
- **DTOs**: suffixed DTO (LoginDTO)
- **Request types**: suffixed REQ (LoginREQ)
- **Response types**: suffixed RESP (LoginRESP)
- **Enum values**: SCREAMING_SNAKE_CASE
- **Hooks**: use prefix, camelCase (useBreakpoint, useDateFormat)
- **Variables/functions**: camelCase

## Component Pattern

```tsx
export type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  variant?: ButtonVariant;
  sizing?: ButtonSizing;
};

const Button = ({ variant = 'primary', sizing = 'md', ...props }: ButtonProps): JSX.Element => {
  return (
    <button
      className={twMerge(theme.base, theme.variant[variant], theme.sizing[sizing], props.className)}
      {...props}
    />
  );
};

export default Button;
```

- Functional components with explicit TypeScript types
- Props destructured with defaults
- Return type: JSX.Element
- Pages wrapped with HOCs: PermissionAccept(), withLoading()
- PageContainer wrapper for page components

## Data Layer (Strict Separation)

**API file** - only axios calls:
```ts
export const loginAPI = (data: LoginREQ): Promise<BaseResponse<LoginRESP>> =>
  api.post('/accounts/login', data);
```

**Service file** - data transformations:
```ts
export const transformLoginResponse = ({ accessToken, ...rest }: LoginRESP): LoginDTO => ({
  accessToken,
  userInfo: transformUserDetailsResponse(rest),
});
```

**In components** - React Query:
```ts
const { mutate, isPending } = useMutation({
  mutationFn: (req: LoginREQ) => loginAPI(req),
  onSuccess: ({ data }) => { /* transform & handle */ },
  onError: (error: AxiosError) => { /* handle error */ },
});
```

## State Management (Zustand)

```ts
type GlobalState = {
  signUpData: SignUpData | null;
  setSignUpData: (data: SignUpData) => void;
  resetSignUpData: () => void;
};

export const useGlobalStore = create<GlobalState>((set) => ({
  signUpData: null,
  setSignUpData: (signUpData) => set({ signUpData }),
  resetSignUpData: () => set({ signUpData: null }),
}));
```

## Forms (React Hook Form + Yup)

```tsx
// Schema defines validation AND infers the type
export const loginSchema = yup.object().shape({
  username: yups.required.string('required.login_username'),
  password: yups.required.string('required.login_password'),
  saveId: yups.optional.boolean,
});

export type LoginInput = yup.InferType<typeof loginSchema>;

// Usage
const { control, handleSubmit } = useForm<LoginInput>({
  resolver: yupResolver<LoginInput>(loginSchema),
  defaultValues: loginSchema.getDefault(),
});
```

Custom yups helpers: yups.required.string(), yups.custom.email(), yups.custom.password(), etc.

## Styling (Tailwind + Theme Objects)

- Theme file per component (button.theme.ts) with variant/size maps
- twMerge() for class composition (never manual string concatenation)
- Semantic color tokens (comp-text-brand, comp-border-danger-strong)
- Custom breakpoints and spacing in src/utils/theme/

## Formatting (Prettier)

- tabWidth: 2
- semi: true
- singleQuote: true
- trailingComma: 'all'
- arrowParens: 'always'
- bracketSameLine: true
- printWidth: 130

## i18n

```ts
const { t: tCommon } = useTranslation('common');
const { t: tForm } = useTranslation('form');
```

All user-facing strings must use translation keys. Multiple namespaces with aliased t functions.

## Error Handling

- Centralized helpers: getExceptionCode(), getErrorMessage()
- Exception codes mapped to form setError() or Notistack snackbar notifications
- Axios interceptors handle 401 (auto-logout) and response unwrapping

## Key Principles

1. **Strict layer separation**: API -> Service -> Component (one-way)
2. **Type safety everywhere**: DTOs, REQ, RESP for every API endpoint
3. **Schema-driven forms**: Yup defines validation + infers TypeScript types
4. **DRY theme system**: Variant objects per component, composed with twMerge
5. **i18n by default**: No hardcoded user-facing strings
6. **Small, focused components**: One responsibility per component
7. **Centralized config**: Environment, theme, constants in dedicated files
