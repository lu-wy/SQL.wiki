 // === Generuj DAX Query SELECTCOLUMNS dla każdej tabeli ===
            Console.WriteLine("\n=== DAX Query SELECT dla każdej tabeli ===");
            foreach (var kvp in tableMap)
            {
                int tableId = kvp.Key;
                string tableName = kvp.Value;

                if (!columnMap.ContainsKey(tableId))
                    continue;

                var columns = columnMap[tableId];

                string daxQuery = $"EVALUATE SELECTCOLUMNS ( '{tableName}'";
                foreach (var col in columns)
                {
                    daxQuery += $", \"{col}\", '{tableName}'[{col}]";
                }
                daxQuery += " )";

                Console.WriteLine($"\n-- Query for {tableName}:\n{daxQuery}");
            }