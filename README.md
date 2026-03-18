# Repository-Name-BatteryHaven
Description: ASP.NET Battery Selling Website
CREATE DATABASE BatteryHaven;

USE BatteryHaven;

CREATE TABLE Users (
    UserID INT PRIMARY KEY IDENTITY,
    Name VARCHAR(50),
    Email VARCHAR(50),
    Password VARCHAR(50)
);

CREATE TABLE Products (
    ProductID INT PRIMARY KEY IDENTITY,
    Name VARCHAR(100),
    Price DECIMAL(10,2),
    Category VARCHAR(50)
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY IDENTITY,
    UserID INT,
    TotalAmount DECIMAL(10,2)
);
<div style="background-color:#0d6efd;color:white;padding:15px;">
    <h2>Battery Haven 🔋</h2>
</div>

<nav style="background:#eee;padding:10px;">
    <a href="Home.aspx">Home</a> |
    <a href="Products.aspx">Products</a> |
    <a href="Cart.aspx">Cart</a> |
    <a href="CustomerCare.aspx">Customer Care</a> |
    <a href="ReturnPolicy.aspx">Return Policy</a>
</nav>
<h3>Login</h3>

Email:
<asp:TextBox ID="txtEmail" runat="server"></asp:TextBox><br />

Password:
<asp:TextBox ID="txtPassword" runat="server" TextMode="Password"></asp:TextBox><br />

<asp:Button ID="btnLogin" runat="server" Text="Login" OnClick="btnLogin_Click" />

<asp:Label ID="lblMessage" runat="server"></asp:Label>
<h2>Our Batteries 🔋</h2>

<asp:Repeater ID="rptProducts" runat="server">
<ItemTemplate>
    <div style="border:1px solid #ccc;padding:10px;margin:10px;">
        <h4><%# Eval("Name") %></h4>
        <p>Price: ₹ <%# Eval("Price") %></p>
        <p>Category: <%# Eval("Category") %></p>
        <asp:Button runat="server" Text="Add to Cart" />
    </div>
</ItemTemplate>
</asp:Repeater>
<h2>Customer Care 📞</h2>

<p>Email: support@batteryhaven.com</p>
<p>Phone: +91 9876543210</p>
<p>Working Hours: 9 AM - 6 PM</p>
<h2>Return Policy 🔄</h2>

<p>
You can return batteries within 7 days of purchase.
The product must be unused and in original condition.
Refund will be processed within 5-7 working days.
</p>
List<string> cart;

protected void Page_Load(object sender, EventArgs e)
{
    if (Session["cart"] == null)
    {
        cart = new List<string>();
    }
    else
    {
        cart = (List<string>)Session["cart"];
    }
}

protected void AddToCart(string product)
{
    cart.Add(product);
    Session["cart"] = cart;
}
INSERT INTO Products (Name, Price, Category) VALUES
('Bike Battery 12V', 1500, 'Bike'),
('Car Battery 45Ah', 5000, 'Car'),
('Inverter Battery 150Ah', 12000, 'Inverter');
