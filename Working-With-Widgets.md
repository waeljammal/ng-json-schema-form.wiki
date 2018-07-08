You can create your own widgets, handlers, validators and error parsers by extending the built in ```DefaultWidgetRegistry```

### Widget Context

A widget context controls the initialisation of a widget, as an example you might want to load some data or
create multiple form groups.

```typescript
export class StringWidgetContext extends WidgetContext<string> {
  private ctrl: FormControl;

  constructor(injector: Injector) {
    super();
  }

  public initialize(): Promise<boolean> {
    return new Promise((resolve) => {
      this.ctrl = this.state.fb.control(this.model || '', this.getValidators());
      const controls = {};
      controls[this.groupId] = this.ctrl;
      this.createFormGroup(controls);
      resolve(true);
    });
  }

  updateModel(model: any) {
    this.ctrl.setValue(model || '');
  }
}
```
Once the promise is resolved the widget will enter a ready state where you can display your component.

```*ngIf="widgetContext.ready"```

### Custom Widget Component

Creating a component is very easy, you can optionally create a widget context to further customise your widget otherwise you can use one of the built in contexts.

```
ArrayWidgetContext
AtomicWidgetContext
BooleanWidgetContext
DateTimeWidgetContext
DateWidgetContext
NumberWidgetContext
ObjectOneOfWidgetContext
ObjectWidgetContext
StringEnumWidgetContext
StringWidgetContext
```

To create your component you will extend ```WidgetAbstractComponent<T>``` where T extends WidgetContext<T>, below is the provided String widget.

```typescript
import {Component} from '@angular/core';
import {WidgetAbstractComponent} from '../core/widget.abstract.component';
import {StringWidgetContext} from '../context/string.widget.context';

@Component({
  selector: 'ng-json-editor-widget-string',
  template: `
    <mat-form-field [formGroup]="widgetContext.formGroup"
                    [hidden]="widgetContext.hidden"
                    *ngIf="widgetContext.ready">
      <input matInput
             [attr.disabled]="widgetContext.schema.options?.readOnly ? true : null"
             [attr.maxLength]="widgetContext.schema.maxLength || null"
             [attr.minLength]="widgetContext.schema.minLength || null"
             [attr.min]="widgetContext.schema.minimum || null"
             [attr.max]="widgetContext.schema.maximum || null"
             [placeholder]="widgetContext.schema.title"
             [formControlName]="widgetContext.groupId"
             [required]="widgetContext.required"
             [pattern]="widgetContext.schema.options?.pattern"
             [type]="widgetContext.schema.format || widgetContext.schema.type">
      <mat-hint *ngIf="widgetContext.schema.description">{{widgetContext.schema.description}}</mat-hint>
      <mat-error *ngFor="let error of widgetContext.getAllErrors()">
        {{error.value}}
      </mat-error>
    </mat-form-field>
  `,
  styles: []
})
export class WidgetStringComponent extends WidgetAbstractComponent<StringWidgetContext> {

}
```

### Custom Registry
You can now extend the ```DefaultWidgetRegistry``` and register your custom registry in your module like this.

```typescript
providers: [
  {provide: WidgetRegistry, useClass: CustomWidgetRegistry}
]
```

```typescript
export class CustomWidgetRegistry extends DefaultWidgetRegistry {
  protected registerWidgets(): void {
    super.registerWidgets();

    this.register('[type=object][format=date]', WidgetStringComponent, StringWidgetContext.prototype);
  }
}
```
This lets you register new types or override existing types.

### Adding Extra Validators

You can override the built in validation handler and call super to add extra validators that are not handled by default.

```typescript
export class DefaultWidgetRegistry extends WidgetRegistry {
  public getFormValidator(schema: any, parentSchema: any, required: boolean): ValidatorFn | ValidatorFn[] {
    const validators = super.getFormValidator(schema, parentSchema, required);

    if (schema.min) {
      validators.push(UniversalValidators.min(Number(schema.min)));
    }

    return validators;
  }
}
```

### Register Custom Formats

You can register non standard formats, for instance you might want to add script as a format and render an
ace editor instance instead of a text box, you can prevent schema validation from failing by registering the
custom type.

```typescript
export class DefaultWidgetRegistry extends WidgetRegistry {
  protected registerFormatters() {
    super.registerFormatters();
    this.registerFormat('script', {
      // Validate, return false if invalid or always true
      validate: (data) => true
    });
  }
}
```

### Customise Error Messages

You can handle validation error strings and override existing validation strings.

```typescript
export class DefaultWidgetRegistry extends WidgetRegistry {
  public getValidatorError(key: string, controlName: string, schema: any, detail: any): string {
    switch (key) {
      case 'min':
        return `Value should be >= ${detail.required}`;
      case 'max':
        return `Value should be <= ${detail.required}`;
      default:
        return super.getValidatorError(key, controlName, schema, detail);
    }
  }
}
```