# IEnumerable Extensions

## ToCSV
The ToCSV<T> method is an extension method that converts an IEnumerable<T> collection to a comma-separated value (CSV) string. This method is defined as a static method and can be called on any object that implements the IEnumerable<T> interface.

### Method Signature
```csharp
public static byte[] ToCSV<T>(this IEnumerable<T> items) where T : class
```

### Parameters
items - The IEnumerable<T> collection to be converted to a CSV string.
Return Value
byte[] - A byte array representing the CSV string.
Exceptions
This method does not throw any exceptions.

### Remarks
The ToCSV<T> method creates a new StringBuilder object and iterates through each item in the IEnumerable<T> collection. For each item, the method retrieves the properties of the object using reflection and appends the values to the StringBuilder object, separated by commas. Each row is terminated by a newline character.

### Example
```csharp
// Create a list of custom objects
List<Person> people = new List<Person>();
people.Add(new Person() { Name = "John Doe", Age = 30 });
people.Add(new Person() { Name = "Jane Smith", Age = 25 });
people.Add(new Person() { Name = "Bob Johnson", Age = 40 });

// Convert the list to a CSV string
byte[] csvBytes = people.ToCSV();

// Convert the byte array to a string
string csvString = Encoding.UTF8.GetString(csvBytes);

// Display the contents of the CSV string
Console.WriteLine(csvString);

```csharp
Output:
Name,Age
John Doe,30
Jane Smith,25
Bob Johnson,40
```


## ToDataTable
The ToDataTable<T> method is an extension method that converts an IEnumerable<T> collection to a DataTable object. This method is defined as a static method and can be called on any object that implements the IEnumerable<T> interface.

### Method Signature
```csharp
public static DataTable ToDataTable<T>(this IEnumerable<T> items)
```

### Parameters
items - The IEnumerable<T> collection to be converted to a DataTable object.
Return Value
DataTable - A new DataTable object containing the data from the IEnumerable<T> collection.
Exceptions
This method does not throw any exceptions.

### Remarks
The ToDataTable<T> method creates a new DataTable object and adds columns based on the properties of the generic type T. The method then iterates through each item in the IEnumerable<T> collection and adds a new row to the DataTable object with the values of the corresponding properties.

If the IEnumerable<T> collection is empty or null, the method returns an empty DataTable object.

### Example
```csharp
// Create a list of custom objects
List<Person> people = new List<Person>();
people.Add(new Person() { Name = "John Doe", Age = 30 });
people.Add(new Person() { Name = "Jane Smith", Age = 25 });
people.Add(new Person() { Name = "Bob Johnson", Age = 40 });

// Convert the list to a DataTable object
DataTable dataTable = people.ToDataTable();

// Display the contents of the DataTable object
foreach (DataRow row in dataTable.Rows)
{
    Console.WriteLine("{0}, {1}", row["Name"], row["Age"]);
}
```

Output:
```csharp
John Doe, 30
Jane Smith, 25
Bob Johnson, 40
```
