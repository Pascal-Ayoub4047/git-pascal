# git-pascal
# public string Title { get; } = title;        Encapsulation: The title variable can be read but cannot be changed directly.

# public class Dvd(string title) : LibraryItem(title)        inheritance: The Dvd class inherits from LibraryItem, so it automatically gets the title variable instead of rewriting the same code.

# foreach (var item in items) Console.WriteLine($"{item.Title}: {item.LoanDays} days");   Polymorphism: The loop gets different LoanDays values depending on the item type.

# public abstract int LoanDays { get; }    Abstract: LoanDays is declared without code, so each item class must define it.
practice line 
