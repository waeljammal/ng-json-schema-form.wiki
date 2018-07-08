You can create your own widgets, handlers, validators and error parsers by extending the built in ```DefaultWidgetRegistry```

### Custom Registry
```typescript
export class CustomWidgetRegistry extends DefaultWidgetRegistry {
  protected registerWidgets(): void {
    super.registerWidgets();

    this.register('[type=object][format=date]', MyCustomPickerComponent, MyCustomPickerContext.prototype);
  }
}
```
This lets you register new types or override existing types.

### Widget Context

A widget context controls the initialisation of a widget, as an example you might want to load some data or
create multiple form groups.

```typescript
export class MyCustomPickerComponent extends WidgetContext<string> {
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