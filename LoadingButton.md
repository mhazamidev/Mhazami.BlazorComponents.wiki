## How to use?    
```
 <LoadingButton Text="Save" EnableLoading="true" />
```    
## Atributes    
### Text:    
Gets a string. Sets a lable for the component.    
### CssClass:    
Gets a string. To inject a css class into the component.    
### EnableLoading:    
Gets a boolean. it shows a loading gif if its value is true.    
## Events:    
### OnClick:    
Geta a void method. It will be called when client click on it.    
```
 <LoadingButton Text="Save" CssClass="my-style" EnableLoading="true" OnClick="Click" />

 @code{
    async Task Click()
    {

    }
 }
```    

![multi-laying](https://github.com/user-attachments/assets/0c1d7861-7fb7-48cf-af91-ed8d44533928)

