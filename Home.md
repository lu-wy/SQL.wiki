using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;
using Microsoft.Extensions.Configuration;

public class DatabaseHandler
    {
        private readonly IConfiguration _configuration;

        public DatabaseHandler(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        public List<T> ExecuteParametrlessStoredProcedure<T>(string procedureName, Func<SqlDataReader, T> mapFunction)
        {
            List<T> results = new List<T>();
            using var connection = new SqlConnection(_configuration.GetConnectionString("MyDatabaseConnection"));
            connection.Open();

            // Transaction
            using var transaction = connection.BeginTransaction();
            try
            {
                // Command
                using var command = connection.CreateCommand();
                command.Transaction = transaction;
                command.CommandType = CommandType.StoredProcedure;
                command.CommandText = procedureName;
                command.CommandTimeout = 60;    // 1 min timeout

                using var reader = command.ExecuteReader();
                {
                    while (reader.Read())
                    {
                        results.Add(mapFunction(reader));
                    }
                }

                reader.Close();
                transaction.Commit();
            }
            catch (Exception)
            {
                transaction.Rollback();
            }

            return results;
        }
    }


namespace MyApp.Services.Db.Implementations
{
    public class DatabaseService : IDatabaseService
    {
        private readonly IConfiguration _configuration;

        public DatabaseService(IConfiguration configuration)
        {
            _configuration = configuration;
        }

        public List<T> ExecuteStoredProcedureWithTableName<T>(string procedureName, string tableName, Func<SqlDataReader, T> mapFunction)
        {
            List<T> results = new List<T>();
            using var connection = new SqlConnection(_configuration.GetConnectionString("MyDatabaseConnection"));
            connection.Open();

            using var transaction = connection.BeginTransaction();
            try
            {
                using var command = connection.CreateCommand();
                command.Transaction = transaction;
                command.CommandType = CommandType.StoredProcedure;
                command.CommandText = procedureName;
                command.CommandTimeout = 60;

                // Dodanie parametru tableName
                command.Parameters.Add(new SqlParameter("@TableName", SqlDbType.NVarChar, 128) { Value = tableName });

                using var reader = command.ExecuteReader();
                while (reader.Read())
                {
                    results.Add(mapFunction(reader));
                }

                transaction.Commit();
            }
            catch (Exception)
            {
                transaction.Rollback();
            }

            return results;
        }
    }
}


