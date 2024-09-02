# Checkbox
## **How to use ?**
```
<Checkbox />
```    
## Attributes    
### IsChecked :     
Specifies the value of the checkbox and receives a Boolean type.its Default value is false.    
```
<Checkbox IsChecked="true" />
```

### DisplayName :    
Specifies the label of the checkbox and receives a string value.    
```
<Checkbox DisplayName="Remember me" />
```
***


### CssClass:    
It receives a CSS class and you can decorate the component using this feature.    
```
<Checkbox CssClass="my-style" />
```

## Events:       
### OnChecked :         
receives a void method with Boolean input. it will be called when the checkbox value is changed. 

```
<Checkbox OnChecked="OnChecked" />

@code{

 void OnChecked(bool value)
      {
      }
}
```