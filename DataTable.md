# Datable Extensions

### ToCSV
Converts a DataTable into a CSV and get its **bytes**.

```csharp
bytes[] csvBytes = dataTableObject.ToCSV();
```


### To
Converts each DataRow in the DataTable into a object.

```csharp
IEnumerable<Person> csvBytes = peopleDataTable.ToCSV();
```