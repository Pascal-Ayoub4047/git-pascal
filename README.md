# git-pascal
# public string Title { get; } = title;        Encapsulation: LibraryItem keeps the variable title read-only "get" so callers can read it without changing it directly.

# public class Dvd(string title) : LibraryItem(title)        inheritance: All these classes extend LibraryItem to reuse the variable title.

# foreach (var item in items) Console.WriteLine($"{item.Title}: {item.LoanDays} days");   Polymorphism: The loop reads LoanDays through LibraryItem and gets 14, 7, or 3                                                                                                          based on each item's runtime type without changing the loop.

# public abstract int LoanDays { get; }    Abstract: is abstract and declares LoanDays as an abstract contract without implementing how each item calculates it.
