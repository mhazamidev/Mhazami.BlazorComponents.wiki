## How to use?    
`<DropDownList Items="@people" TextField="Name" MultiSelect="true" ValueField="Id"  />`    
```
@code{
   private List<Person> people = Person.Model();
   private List<Person> people2 = Person.Model2();

   public class Person {
           public int Id { get; set; }
           public string Name { get; set; }
       
           public static List<Person> Model()
           {
               return new List<Person>
               {
                   new Person { Id = 1,Name="John"},
                   new Person { Id = 2,Name="Sarah"},
                   new Person { Id = 3,Name="Jack"},
                   new Person { Id = 4,Name="Jili"},
                   new Person { Id = 5,Name="Tomas"},
               };
           }
       
           public static List<Person> Model2()
           {
               return new List<Person>
               {
                   new Person { Id = 1,Name="John"},
       
                   new Person { Id = 4,Name="Jili"},
                   new Person { Id = 5,Name="Tomas"},
               };
           }
       }
}
```    
## Attributes    
### Items:    
Gets a IEnumerable<object> type. The component receives its Model using this Attribute.    
## TextField:    
Gets a string value. We send the property name related to the display of each item as input.    
### ValueField:    
Gets a string value. We send the property name corresponding to the key of each item as input
### DefaultTitle:    
Gets a string value. for setting a default text of the component.    
### Id:    
Gets . string value. Gets a unique value for id attribute of component.    
### Value:    
Gets a string value. for setting a default value.    
### CustomClass:    
Gets a string value. To inject a css class into the component.    
### MultiSelect:    
Gets a boolean. set it true if you want the component Multi select.(Default value is false)    
### DisabledItems:    
Gets a IEnumerable<object>. It only works when the MultiSelect property is true. Gets a list of items and disables their selectable property.    
### SelectedItems:    
Gets a IEnumerable<object>. It only works when the MultiSelect property is true. Gets a list of items and select them by default.  
## Events:      
### OnChangeAction:    
Gets a method with a object as input. It will be called when an item is selected.    
### OnChangeMultiAction:    
Gets a method with a IEnumerable<object> as input. It only works when the MultiSelect property is true.It will be called when an item is selected.   
 
![multi-laying](https://github.com/user-attachments/assets/e9f8ae98-e7bb-4527-a21f-2380094f7362)
