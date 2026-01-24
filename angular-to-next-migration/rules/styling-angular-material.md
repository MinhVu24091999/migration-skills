---
title: Angular Material to Alternatives
impact: HIGH
impactDescription: Complete UI component library replacement
tags: styling, angular-material, ui-library, components
---

## Angular Material to Alternatives

Angular Material is tightly integrated with Angular. For Next.js, consider alternatives like shadcn/ui, Radix UI, Material UI, or Chakra UI.

**Angular Material (before):**

```typescript
// app.module.ts
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatCardModule } from '@angular/material/card';
import { MatDialogModule } from '@angular/material/dialog';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatTableModule } from '@angular/material/table';

@NgModule({
  imports: [
    MatButtonModule,
    MatInputModule,
    MatCardModule,
    MatDialogModule,
    MatSnackBarModule,
    MatTableModule,
  ],
})
export class AppModule {}
```

```typescript
// component.ts
@Component({
  template: `
    <mat-card>
      <mat-card-header>
        <mat-card-title>{{ title }}</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <mat-form-field appearance="outline">
          <mat-label>Email</mat-label>
          <input matInput [formControl]="emailControl" />
          <mat-error *ngIf="emailControl.hasError('required')">
            Email is required
          </mat-error>
        </mat-form-field>
      </mat-card-content>
      <mat-card-actions>
        <button mat-raised-button color="primary" (click)="submit()">
          Submit
        </button>
        <button mat-button (click)="openDialog()">More Info</button>
      </mat-card-actions>
    </mat-card>
  `,
})
export class MyComponent {
  constructor(
    private dialog: MatDialog,
    private snackBar: MatSnackBar
  ) {}

  openDialog() {
    this.dialog.open(DialogComponent, {
      width: '400px',
      data: { title: 'Information' },
    });
  }

  showNotification(message: string) {
    this.snackBar.open(message, 'Close', {
      duration: 3000,
    });
  }
}
```

**Next.js with shadcn/ui (after):**

```bash
# Initialize shadcn/ui
npx shadcn-ui@latest init

# Add components
npx shadcn-ui@latest add button
npx shadcn-ui@latest add card
npx shadcn-ui@latest add input
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add toast
npx shadcn-ui@latest add table
```

```tsx
// components/MyComponent.tsx
'use client'

import { useState } from 'react'
import { useForm } from 'react-hook-form'
import {
  Card,
  CardHeader,
  CardTitle,
  CardContent,
  CardFooter,
} from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog'
import { useToast } from '@/components/ui/use-toast'

interface FormData {
  email: string
}

export default function MyComponent({ title }: { title: string }) {
  const [dialogOpen, setDialogOpen] = useState(false)
  const { toast } = useToast()
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<FormData>()

  const onSubmit = (data: FormData) => {
    console.log(data)
    toast({
      title: 'Success',
      description: 'Form submitted successfully',
    })
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>{title}</CardTitle>
      </CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit(onSubmit)}>
          <div className="space-y-2">
            <Label htmlFor="email">Email</Label>
            <Input
              id="email"
              type="email"
              {...register('email', { required: 'Email is required' })}
            />
            {errors.email && (
              <p className="text-sm text-destructive">{errors.email.message}</p>
            )}
          </div>
        </form>
      </CardContent>
      <CardFooter className="flex gap-2">
        <Button onClick={handleSubmit(onSubmit)}>Submit</Button>
        <Dialog open={dialogOpen} onOpenChange={setDialogOpen}>
          <DialogTrigger asChild>
            <Button variant="outline">More Info</Button>
          </DialogTrigger>
          <DialogContent>
            <DialogHeader>
              <DialogTitle>Information</DialogTitle>
            </DialogHeader>
            <p>Dialog content here...</p>
          </DialogContent>
        </Dialog>
      </CardFooter>
    </Card>
  )
}
```

**Next.js with Material UI (MUI):**

```bash
npm install @mui/material @emotion/react @emotion/styled
```

```tsx
// components/MyComponent.tsx
'use client'

import { useState } from 'react'
import Card from '@mui/material/Card'
import CardHeader from '@mui/material/CardHeader'
import CardContent from '@mui/material/CardContent'
import CardActions from '@mui/material/CardActions'
import Button from '@mui/material/Button'
import TextField from '@mui/material/TextField'
import Dialog from '@mui/material/Dialog'
import DialogTitle from '@mui/material/DialogTitle'
import DialogContent from '@mui/material/DialogContent'
import Snackbar from '@mui/material/Snackbar'

export default function MyComponent({ title }: { title: string }) {
  const [dialogOpen, setDialogOpen] = useState(false)
  const [snackbarOpen, setSnackbarOpen] = useState(false)
  const [email, setEmail] = useState('')
  const [error, setError] = useState('')

  const handleSubmit = () => {
    if (!email) {
      setError('Email is required')
      return
    }
    setSnackbarOpen(true)
  }

  return (
    <>
      <Card>
        <CardHeader title={title} />
        <CardContent>
          <TextField
            label="Email"
            variant="outlined"
            fullWidth
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            error={!!error}
            helperText={error}
          />
        </CardContent>
        <CardActions>
          <Button variant="contained" onClick={handleSubmit}>
            Submit
          </Button>
          <Button onClick={() => setDialogOpen(true)}>More Info</Button>
        </CardActions>
      </Card>

      <Dialog open={dialogOpen} onClose={() => setDialogOpen(false)}>
        <DialogTitle>Information</DialogTitle>
        <DialogContent>Dialog content here...</DialogContent>
      </Dialog>

      <Snackbar
        open={snackbarOpen}
        autoHideDuration={3000}
        onClose={() => setSnackbarOpen(false)}
        message="Form submitted"
      />
    </>
  )
}
```

**Table Migration:**

```typescript
// Angular Material Table
@Component({
  template: `
    <table mat-table [dataSource]="dataSource">
      <ng-container matColumnDef="name">
        <th mat-header-cell *matHeaderCellDef>Name</th>
        <td mat-cell *matCellDef="let element">{{ element.name }}</td>
      </ng-container>
      <ng-container matColumnDef="email">
        <th mat-header-cell *matHeaderCellDef>Email</th>
        <td mat-cell *matCellDef="let element">{{ element.email }}</td>
      </ng-container>
      <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
      <tr mat-row *matRowDef="let row; columns: displayedColumns"></tr>
    </table>
  `,
})
export class TableComponent {
  displayedColumns = ['name', 'email'];
  dataSource = [...];
}
```

```tsx
// shadcn/ui Table
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'

interface User {
  name: string
  email: string
}

export default function UsersTable({ users }: { users: User[] }) {
  return (
    <Table>
      <TableHeader>
        <TableRow>
          <TableHead>Name</TableHead>
          <TableHead>Email</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>
        {users.map((user) => (
          <TableRow key={user.email}>
            <TableCell>{user.name}</TableCell>
            <TableCell>{user.email}</TableCell>
          </TableRow>
        ))}
      </TableBody>
    </Table>
  )
}
```

**Component Mapping:**

| Angular Material | shadcn/ui | MUI |
|-----------------|-----------|-----|
| `mat-button` | `Button` | `Button` |
| `mat-card` | `Card` | `Card` |
| `mat-input` | `Input` | `TextField` |
| `mat-dialog` | `Dialog` | `Dialog` |
| `mat-snack-bar` | `Toast` | `Snackbar` |
| `mat-table` | `Table` | `Table` |
| `mat-select` | `Select` | `Select` |
| `mat-checkbox` | `Checkbox` | `Checkbox` |
| `mat-radio-group` | `RadioGroup` | `RadioGroup` |
| `mat-tabs` | `Tabs` | `Tabs` |
| `mat-menu` | `DropdownMenu` | `Menu` |
| `mat-progress-spinner` | `Spinner` (custom) | `CircularProgress` |
| `mat-tooltip` | `Tooltip` | `Tooltip` |
| `mat-autocomplete` | `Combobox` | `Autocomplete` |
| `mat-datepicker` | `DatePicker` (custom) | `DatePicker` |

**Mapping:**

| Angular Material Pattern | Next.js Alternative |
|-------------------------|---------------------|
| Module imports | Component imports |
| `MatDialog.open()` | State + Dialog component |
| `MatSnackBar.open()` | Toast hook + Toaster |
| `@angular/material/theming` | CSS variables / Tailwind |
| Form field with mat-error | Input + error message |
| `mat-form-field` appearance | Input variants |
| CDK (Component Dev Kit) | Radix UI primitives |
| MatTableDataSource | Array + map |
| Theming with SCSS | CSS variables or Tailwind config |
