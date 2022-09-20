## Naming Convention
[C# identifier names | Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names)
* Tên “Variable, Class, Property“ phải là danh từ và phải map với 1 cái business cụ thể.
<pre>
//Sai
      public class AddOrderDto { }

      //Đúng
      public class AddingOrderDto { }
</pre>

* Tên “Method“ phải là động từ và bổ nghĩa cho 1 đối tượng.
<pre>
public class OrderService 
{
   // Đúng
   Task CreateAsync(AddingOrderDto dto){}
   
   //Không nên, lý do là vì mình đang đứng trên đối tượng là order và tất cả những cái hành động
   //bên dưới đều thuộc về order
   Task CreateOrderAsync(AddingOrderDto dto){}
   
   // Không nên
   Task CreateAsync(AddingOrderDto addingOrderDto){}
}
</pre>
* “Namespaces“  phải có nghĩa và cũng phải là 1 Danh Từ vì nó dùng để nhóm các đối đượng lại.
<pre>
//Đúng
namespace Janbox.User.Management.Services
{
  public interface IOrderService{}
}

//Không nên
namespace Janbox.User.Management.Services.Order
{
  public interface IOrderService{}
}
</pre>
* Global variable bắt đầu phải với ký tự “_“ và chữ cái đầu tiên viết thường.
<pre>
namespace Janbox.User.Management.Services
{
  public class OrderService
  {
      private int _orderNumber
  }
}
</pre>
## Coding Convention
* Tuân thủ solid principles [DIP in the Wild](https://martinfowler.com/articles/dipInTheWild.html) 
* “Dependency injection“ tất cả các đối tượng inject phải là 1 interface
<pre>
namespace Janbox.User.Management.Services
{
  public class OrderService 
  {
      //Đúng
      public OrderService(ICustomerService customerService){}
      
      //Sai vì sau này không thể mock test  
      public OrderService(CustomerService customerService){}
  }
}
</pre>
* “Method“ Số lượng code trong 1 method không vượt quá 100 lines, và 1 method chỉ nên handle 1 hành động.
<pre>
//Sai
entity CreateOrder() 
{
    var entity = dbContext.Orders.Add(new Order());
    dbContext.Payment.Update(new Payment())
    return entity
}
/************** đúng 
entity CreateOrder() 
{
  reutrn dbContext.Orders.Add(new Order());
}

void UpdatePayment() 
{
 dbContext.Payment.Update(new Payment())
}

void Orchestrator Method
{
   CreateOrder()
   UpdatePayment()
}
</pre>
* “Local variable“ sử dụng general “var“
<pre>
void Create() 
{
   // dúng
   var orderId = ....;
   
   //không nên
   int orderId = ....;
}
</pre>
* Không được try catch nuốt lỗi trong method mà phải nên để nó throw ra ngoài cái global exception
<pre>
// Sai
entity Create() 
{
  try
  {
     reutrn dbContext.Orders.Add(new Order());
  }catch(exception ex)
  {
     return null;
  }
}

// đúng
entity Create() 
{
  reutrn dbContext.Orders.Add(new Order());
}
</pre>