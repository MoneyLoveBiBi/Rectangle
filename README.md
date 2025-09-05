# Rectangle
# Name: Bridgett Sanders
# Course Number: [Enter Your Course Number]
# Lab Title: Rectangle Class Program

class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def perimeter(self):
        """Calculate the perimeter of the rectangle."""
        return 2 * (self.width + self.height)

    def area(self):
        """Calculate the area of the rectangle."""
        return self.width * self.height

    def __str__(self):
        """Return a string representation of the rectangle details."""
        return (f"Rectangle with width = {self.width}, height = {self.height}, "
                f"perimeter = {self.perimeter()}, area = {self.area()}")

# --- Main Program ---
def main():
    # Example: Create a rectangle
    width = float(input("Enter the width of the rectangle: "))
    height = float(input("Enter the height of the rectangle: "))
    
    rect = Rectangle(width, height)
    
    print("\n--- Rectangle Details ---")
    print(f"Width: {rect.width}")
    print(f"Height: {rect.height}")
    print(f"Perimeter: {rect.perimeter()}")
    print(f"Area: {rect.area()}")
    print("\nUsing __str__ method:")
    print(rect)

if __name__ == "__main__":
    main()
