
            var columnMap = new Dictionary<int, List<string>>();
            using (var colCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_COLUMNS", conn))
            using (var colReader = colCmd.ExecuteReader())
            {
                while (colReader.Read())
                {
                    int tableId = Convert.ToInt32(colReader["TableID"]);
                    string columnName = colReader["ExplicitName"].ToString();

                    if (!columnMap.ContainsKey(tableId))
                        columnMap[tableId] = new List<string>();

                    columnMap[tableId].Add(columnName);
                }
            }