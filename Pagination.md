## How to use?    
```
<Pagination CurrentPage="1" PaseSize="10" TotalPages="25" OnPageChange="OnChange" />

@code {
    async Task OnChange(int currentPage)
    {

    }
}
```    
## Attributes    
### CurrentPage:    
Gets a integer. Gets the current page of the pagination.    
### PaseSize:    
Gets a integer. Gets the page size of the pagination.(Default value is 10)    
### TotalPages:    
Gets a integer. Gets total page number.    
## Events    
### OnPageChange:    
Gets a method with integer as input. Will be called when client change page.    

![multi-laying](https://github.com/user-attachments/assets/434d4aca-c4a2-4148-9306-18b4acd99abf)
