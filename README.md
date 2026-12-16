# Dynamic-E-commerce-Cart-Management-System.py
# DYNAMIC E-COMMERCE CART MANAGEMENT SYSTEM
# Using List, Tuple and Dictionary

# Product dictionary
# Product ID: (Product Name, Price)

products = {
    101: ("Laptop", 50000),
    102: ("Mobile", 20000),
    103: ("Headphones", 1500),
    104: ("Keyboard", 1000),
    105: ("Mouse", 500),
    106: ("Smart Watch", 3000)
}

# List to store cart product IDs
cart = []

# Dictionary to store product quantities
quantities = {}


# Function to display products
def display_products():
    print("\n========== AVAILABLE PRODUCTS ==========")

    print("ID\tProduct Name\tPrice")

    for product_id, details in products.items():
        name, price = details
        print(f"{product_id}\t{name}\t\tRs.{price}")


# Function to add products
def add_to_cart():
    display_products()

    try:
        product_id = int(input("\nEnter Product ID: "))
        quantity = int(input("Enter Quantity: "))

        if product_id not in products:
            print("Product not found!")

        elif quantity <= 0:
            print("Quantity must be positive!")

        else:
            if product_id not in cart:
                cart.append(product_id)
                quantities[product_id] = quantity
            else:
                quantities[product_id] += quantity

            print("Product added to cart successfully!")

    except ValueError:
        print("Please enter valid numbers!")


# Function to remove products
def remove_from_cart():
    try:
        product_id = int(input("\nEnter Product ID to remove: "))

        if product_id in cart:
            cart.remove(product_id)
            del quantities[product_id]

            print("Product removed successfully!")

        else:
            print("Product not found in cart!")

    except ValueError:
        print("Invalid Product ID!")


# Function to update quantity
def update_quantity():
    try:
        product_id = int(input("\nEnter Product ID: "))

        if product_id in cart:
            quantity = int(input("Enter new quantity: "))

            if quantity > 0:
                quantities[product_id] = quantity
                print("Quantity updated successfully!")

            else:
                print("Quantity must be greater than zero!")

        else:
            print("Product not found in cart!")

    except ValueError:
        print("Please enter valid numbers!")


# Function to view cart
def view_cart():
    print("\n========== YOUR SHOPPING CART ==========")

    if not cart:
        print("Your cart is empty!")
        return

    total = 0

    print("Product\t\tPrice\tQuantity\tSubtotal")

    for product_id in cart:
        name, price = products[product_id]
        quantity = quantities[product_id]

        subtotal = price * quantity
        total += subtotal

        print(f"{name}\tRs.{price}\t{quantity}\t\tRs.{subtotal}")

    print("----------------------------------------")
    print("Total Amount: Rs.", total)


# Function to checkout
def checkout():
    if not cart:
        print("\nYour cart is empty!")
        return

    print("\n========== FINAL BILL ==========")

    total = 0

    for product_id in cart:
        name, price = products[product_id]
        quantity = quantities[product_id]

        subtotal = price * quantity
        total += subtotal

        print(f"{name} x {quantity} = Rs.{subtotal}")

    print("--------------------------------")
    print("Total Products:", len(cart))
    print("Final Amount: Rs.", total)
    print("--------------------------------")
    print("Thank you for shopping!")

    cart.clear()
    quantities.clear()


# Main menu
while True:

    print("\n================================")
    print("     DYNAMIC E-COMMERCE CART")
    print("================================")

    print("1. Display Products")
    print("2. Add Product to Cart")
    print("3. Remove Product from Cart")
    print("4. Update Product Quantity")
    print("5. View Shopping Cart")
    print("6. Checkout")
    print("7. Exit")

    choice = input("\nEnter your choice: ")

    if choice == "1":
        display_products()

    elif choice == "2":
        add_to_cart()

    elif choice == "3":
        remove_from_cart()

    elif choice == "4":
        update_quantity()

    elif choice == "5":
        view_cart()

    elif choice == "6":
        checkout()

    elif choice == "7":
        print("\nThank you for visiting our store!")
        break

    else:
        print("Invalid choice! Please try again.")
