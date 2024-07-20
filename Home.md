# [restaurant-ui] Design Document

## Icons

[Material Symbols & Icons](https://fonts.google.com/icons)

## CSS framework
[Materialize](https://materializecss.com/)

## External Components
[Angular Material](https://material.angular.io/)

### Form
![Sign In form](https://github.com/mandimartins/restaurant-ui-wiki/blob/main/img/form.png)

## Internal Components

### Error message component
This component expects a list of ErrorMessage

```typescript
class ErrorMessage{
  public readonly Title: string;
  public readonly Content:string;

  constructor(private _title:string, private _content: string) {
    this.Title = _title;
    this.Content = _content;
  }

```

![Error message component style](https://github.com/mandimartins/restaurant-ui-wiki/blob/main/img/error-bar-component.png)

## Admin panel

![Admin panel of restauran-ui project](https://github.com/mandimartins/restaurant-ui-wiki/blob/main/img/admin-panel.png)

