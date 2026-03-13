# Shopping-cart-using-List-ADT
Data structure practical program 
# Shopping Cart using List ADT

cart = []

while True:
    print("\n1.Add Item 2.Remove Item 3.View Cart 4.Exit")
    choice = int(input("Enter choice: "))

    if choice == 1:
        item = input("Enter item name: ")
        cart.append(item)
        print("Item added to cart")

    elif choice == 2:
        item = input("Enter item to remove: ")
        if item in cart:
            cart.remove(item)
            print("Item removed")
        else:
            print("Item not found")

    elif choice == 3:
        print("Cart items:", cart)

    elif choice == 4:
        break

    else:
        print("Invalid choice")
  output:
  1.Add Item 2.Remove Item 3.View Cart 4.Exit
Enter choice: 1
Enter item name: Book
Item added to cart

Enter choice: 1
Enter item name: Pen
Item added to cart

Enter choice: 3
Cart items: ['Book', 'Pen']
