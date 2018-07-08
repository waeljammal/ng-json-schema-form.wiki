## Quick Start

### Install the library by running
```
npm i @robotandspark/ng-json-schema-form
```

### Dependencies

* Angular 6+ (Not tested with 5)
* Material 6+

### Add the ```NgJsonEditorModule``` to your app module or shared module
```typescript
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import {NgJsonEditorModule} from '../../projects/ng-json-schema-form/src/lib/ng-json-editor.module';
import {CommonModule} from '@angular/common';
import {BrowserAnimationsModule} from '@angular/platform-browser/animations';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    CommonModule,
    BrowserAnimationsModule,
    NgJsonEditorModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### Include the component and listen for changes
```html
<ng-json-editor [schema]="schema"
                [model]="model"
                (onChange)="onModelChanged($event)">

</ng-json-editor>
```