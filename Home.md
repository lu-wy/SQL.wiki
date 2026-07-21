using System.Data;
using System.Linq;
using Apache.Arrow;
using Apache.Arrow.Ipc;
using Apache.Arrow.Types;

private DataTable ConvertArrowToDataTable(ArrowStreamReader reader)
{
    var dataTable = new DataTable();
    bool isFirstBatch = true;

    while (true)
    {
        var batch = reader.ReadNextRecordBatch();
        if (batch == null) break;

        // Konwertujemy IEnumerable do listy dla szybszego dostępu
        var arrays = batch.Arrays.ToList();

        // Dla pierwszej partii - tworzymy strukturę tabeli
        if (isFirstBatch)
        {
            for (int i = 0; i < batch.Schema.FieldsList.Count; i++)
            {
                var field = batch.Schema.FieldsList[i];
                // Pobieramy typ .NET na podstawie ArrowTypeId
                var columnType = GetNetTypeFromArrowType(field.DataType.TypeId);
                dataTable.Columns.Add(field.Name, columnType);
            }
            isFirstBatch = false;
        }

        // Dodajemy wiersze
        for (int rowIndex = 0; rowIndex < batch.Length; rowIndex++)
        {
            var row = dataTable.NewRow();
            for (int colIndex = 0; colIndex < arrays.Count; colIndex++)
            {
                var array = arrays[colIndex];
                var value = GetValueFromArrowArray(array, rowIndex);
                row[colIndex] = value ?? DBNull.Value;
            }
            dataTable.Rows.Add(row);
        }
    }

    return dataTable;
}

/// <summary>
/// Konwertuje ArrowTypeId na typ .NET
/// </summary>
private Type GetNetTypeFromArrowType(ArrowTypeId typeId)
{
    return typeId switch
    {
        ArrowTypeId.Boolean => typeof(bool),
        ArrowTypeId.Int8 => typeof(sbyte),
        ArrowTypeId.Int16 => typeof(short),
        ArrowTypeId.Int32 => typeof(int),
        ArrowTypeId.Int64 => typeof(long),
        ArrowTypeId.UInt8 => typeof(byte),
        ArrowTypeId.UInt16 => typeof(ushort),
        ArrowTypeId.UInt32 => typeof(uint),
        ArrowTypeId.UInt64 => typeof(ulong),
        ArrowTypeId.Float => typeof(float),
        ArrowTypeId.Double => typeof(double),
        ArrowTypeId.String => typeof(string),
        ArrowTypeId.Date32 => typeof(DateTime),
        ArrowTypeId.Date64 => typeof(DateTime),
        ArrowTypeId.Timestamp => typeof(DateTime),
        ArrowTypeId.Decimal128 => typeof(decimal),
        ArrowTypeId.Decimal256 => typeof(decimal),
        ArrowTypeId.Binary => typeof(byte[]),
        ArrowTypeId.FixedSizeBinary => typeof(byte[]),
        ArrowTypeId.Null => typeof(object),
        _ => typeof(object)
    };
}

/// <summary>
/// Pobiera wartość z tablicy Arrow na podstawie indeksu
/// </summary>
private object GetValueFromArrowArray(IArrowArray array, int index)
{
    // Sprawdzamy czy wartość jest nullem
    if (array.IsNull(index))
        return DBNull.Value;

    return array switch
    {
        BooleanArray boolArray => boolArray.GetValue(index),
        Int8Array sbyteArray => sbyteArray.GetValue(index),
        Int16Array shortArray => shortArray.GetValue(index),
        Int32Array intArray => intArray.GetValue(index),
        Int64Array longArray => longArray.GetValue(index),
        UInt8Array byteArray => byteArray.GetValue(index),
        UInt16Array ushortArray => ushortArray.GetValue(index),
        UInt32Array uintArray => uintArray.GetValue(index),
        UInt64Array ulongArray => ulongArray.GetValue(index),
        FloatArray floatArray => floatArray.GetValue(index),
        DoubleArray doubleArray => doubleArray.GetValue(index),
        StringArray stringArray => stringArray.GetString(index),
        Date32Array date32Array => date32Array.GetValue(index),
        Date64Array date64Array => date64Array.GetValue(index),
        TimestampArray timestampArray => timestampArray.GetValue(index),
        Decimal128Array decimal128Array => decimal128Array.GetValue(index),
        Decimal256Array decimal256Array => decimal256Array.GetValue(index),
        BinaryArray binaryArray => binaryArray.GetBytes(index).ToArray(),
        FixedSizeBinaryArray fixedBinaryArray => fixedBinaryArray.GetBytes(index).ToArray(),
        _ => null
    };
}