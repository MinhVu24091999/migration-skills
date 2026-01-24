---
title: FormControl to register/Controller
impact: HIGH
impactDescription: Individual field management
tags: forms, formcontrol, register, controller
---

## FormControl to register/Controller

Angular's FormControl manages individual form fields. React Hook Form uses `register` or `Controller`.

**Angular FormControl (before):**

```typescript
// Standalone FormControl
export class SearchComponent {
  searchControl = new FormControl('', Validators.required);

  ngOnInit(): void {
    // Listen to value changes
    this.searchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged()
    ).subscribe(value => {
      this.search(value);
    });

    // Programmatic updates
    this.searchControl.setValue('initial value');
    this.searchControl.reset();
    this.searchControl.disable();
    this.searchControl.enable();

    // Check state
    console.log(this.searchControl.value);
    console.log(this.searchControl.valid);
    console.log(this.searchControl.touched);
    console.log(this.searchControl.dirty);
  }
}

// In form group
this.form = this.fb.group({
  firstName: new FormControl('', [Validators.required]),
  lastName: new FormControl(''),
  email: new FormControl('', [Validators.required, Validators.email]),
});

// Custom input component with ControlValueAccessor
@Component({
  selector: 'app-custom-input',
  template: `<input [value]="value" (input)="onChange($event.target.value)">`,
  providers: [{
    provide: NG_VALUE_ACCESSOR,
    useExisting: CustomInputComponent,
    multi: true
  }]
})
export class CustomInputComponent implements ControlValueAccessor {
  value = '';
  onChange = (_: any) => {};
  onTouched = () => {};

  writeValue(value: string): void {
    this.value = value;
  }

  registerOnChange(fn: any): void {
    this.onChange = fn;
  }

  registerOnTouched(fn: any): void {
    this.onTouched = fn;
  }
}
```

**Next.js register/Controller (after):**

**Pattern 1: Basic register (for native inputs)**

```tsx
'use client'

import { useForm } from 'react-hook-form'

export default function SearchForm() {
  const {
    register,
    watch,
    setValue,
    reset,
    formState: { isValid, touchedFields, dirtyFields },
  } = useForm({
    defaultValues: { search: '' },
  })

  // Watch value changes (like valueChanges)
  const searchValue = watch('search')

  useEffect(() => {
    const timer = setTimeout(() => {
      if (searchValue) {
        performSearch(searchValue)
      }
    }, 300)
    return () => clearTimeout(timer)
  }, [searchValue])

  // Programmatic updates
  const handleSetValue = () => {
    setValue('search', 'initial value')
  }

  const handleReset = () => {
    reset()
  }

  // Check state
  console.log(searchValue)        // value
  console.log(isValid)            // valid
  console.log(touchedFields.search) // touched
  console.log(dirtyFields.search)   // dirty

  return (
    <form>
      <input {...register('search', { required: true })} />
    </form>
  )
}
```

**Pattern 2: Controller (for custom components)**

```tsx
'use client'

import { useForm, Controller } from 'react-hook-form'
import DatePicker from 'react-datepicker'
import Select from 'react-select'

export default function FormWithCustomInputs() {
  const { control, handleSubmit } = useForm({
    defaultValues: {
      date: new Date(),
      country: null,
    },
  })

  return (
    <form onSubmit={handleSubmit(console.log)}>
      {/* Controller for DatePicker */}
      <Controller
        name="date"
        control={control}
        rules={{ required: true }}
        render={({ field, fieldState }) => (
          <>
            <DatePicker
              selected={field.value}
              onChange={field.onChange}
              onBlur={field.onBlur}
            />
            {fieldState.error && <span>Date is required</span>}
          </>
        )}
      />

      {/* Controller for React Select */}
      <Controller
        name="country"
        control={control}
        rules={{ required: true }}
        render={({ field, fieldState }) => (
          <>
            <Select
              {...field}
              options={countryOptions}
              isClearable
            />
            {fieldState.error && <span>Country is required</span>}
          </>
        )}
      />

      <button type="submit">Submit</button>
    </form>
  )
}
```

**Creating controlled custom input:**

```tsx
// components/CustomInput.tsx
import { forwardRef } from 'react'

interface CustomInputProps {
  value: string
  onChange: (value: string) => void
  onBlur: () => void
  name: string
  error?: string
}

const CustomInput = forwardRef<HTMLInputElement, CustomInputProps>(
  ({ value, onChange, onBlur, name, error }, ref) => {
    return (
      <div className="custom-input">
        <input
          ref={ref}
          name={name}
          value={value}
          onChange={(e) => onChange(e.target.value)}
          onBlur={onBlur}
        />
        {error && <span className="error">{error}</span>}
      </div>
    )
  }
)

// Usage with Controller
<Controller
  name="customField"
  control={control}
  render={({ field, fieldState }) => (
    <CustomInput
      {...field}
      error={fieldState.error?.message}
    />
  )}
/>
```

**Mapping:**

| Angular FormControl | React Hook Form |
|--------------------|-----------------|
| `new FormControl(initial)` | `defaultValues: { field: initial }` |
| `control.valueChanges` | `watch('field')` |
| `control.setValue(v)` | `setValue('field', v)` |
| `control.reset()` | `reset()` |
| `control.disable()` | `disabled` prop on input |
| `control.value` | `getValues('field')` or `watch` |
| `control.valid` | `formState.isValid` |
| `control.touched` | `formState.touchedFields.field` |
| `control.dirty` | `formState.dirtyFields.field` |
| ControlValueAccessor | `Controller` component |
