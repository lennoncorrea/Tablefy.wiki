# Datable Extensions

## To
The To<T> method is a generic method that converts a DataTable object to a collection of objects of type T. This method is defined as a static method and can be called on any DataTable object.

### Method Signature
```csharp
public static IEnumerable<T> To<T>(this DataTable table) where T : class
```

### Parameters
table - The DataTable object to be converted to a collection of objects of type T.
Return Value
IEnumerable<T> - A collection of objects of type T containing the data from the DataTable object.

### Remarks
The To<T> method creates a new instance of T for each row in the DataTable object. The properties of the object are then set based on the column values of the corresponding row. The method uses reflection to create and set the properties of the object.


### Example
```csharp
// Create a DataTable object
DataTable dataTable = new DataTable();
dataTable.Columns.Add("Name", typeof(string));
dataTable.Columns.Add("Age", typeof(int));
dataTable.Rows.Add("John Doe", 30);
dataTable.Rows.Add("Jane Smith", 25);
dataTable.Rows.Add("Bob Johnson", 40);

// Convert the DataTable object to a collection of Person objects
IEnumerable<Person> people = dataTable.To<Person>();

// Display the contents of the collection
foreach (Person person in people)
{
    Console.WriteLine("{0}, {1}", person.Name, person.Age);
}
```

```csharp
John Doe, 30
Jane Smith, 25
Bob Johnson, 40
```


## ToCSV
The ToCSV method is an extension method that converts a DataTable object to a comma-separated value (CSV) string. This method is defined as a static method and can be called on any DataTable object.

### Method Signature
```csharp
public static byte[] ToCSV(this DataTable dataTable)
```

### Parameters
dataTable - The DataTable object to be converted to a CSV string.
Return Value
byte[] - A byte array representing the CSV string.

### Remarks
The ToCSV method creates a new StringBuilder object and iterates through each row and column in the DataTable object. For each column, the method retrieves the column name and value and appends them to the StringBuilder object, separated by commas. Each row is terminated by a newline character.

### Example
```csharp
// Create a DataTable object
DataTable dataTable = new DataTable();
dataTable.Columns.Add("Name", typeof(string));
dataTable.Columns.Add("Age", typeof(int));
dataTable.Rows.Add("John Doe", 30);
dataTable.Rows.Add("Jane Smith", 25);
dataTable.Rows.Add("Bob Johnson", 40);

// Convert the DataTable object to a CSV string
byte[] csvBytes = dataTable.ToCSV();

// Convert the byte array to a string
string csvString = Encoding.UTF8.GetString(csvBytes);

// Display the contents of the CSV string
Console.WriteLine(csvString);

```

```csharp
Name,Age
John Doe,30
Jane Smith,25
Bob Johnson,40
```
