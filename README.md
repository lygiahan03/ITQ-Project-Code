# ITQ-Project-Code
# Python Scripts

**1. DATA CLEANING**

**#Columns to keep**

    keep_cols = ['COUNTRY', 'INDICATOR', 'TYPE_OF_TRANSFORMATION', 'FREQUENCY', 'SCALE', 
             'TR_DIRECTION', 'TRADE_FLOW', 'INDEX_TYPE', 'VALUATION', 'FULL_DESCRIPTION', 'SERIES_NAME']

    international_trade_new = international_trade.drop(columns=[col for col in international_trade.columns if col not in keep_cols])

    print("\nDataset after deleting nullable columns:\n", international_trade_new)

    print(international_trade_new.columns.tolist())

**#Fill missing values in Scale column**

    missing_scale = international_trade_new['SCALE'].isna().sum()

    print(f"Missing values in SCALE: {missing_scale} values")

**#Filter rows where SCALE is null**

    filtered_df = international_trade_new[international_trade_new['SCALE']=='Units']

**#Count distinct INDICATOR values**

    distinct_count = filtered_df['INDICATOR'].nunique()

    print(f"Number of distinct INDICATOR values where SCALE is null: {distinct_count}")

**#See what they are the distinct values in INDICATOR**

    distinct_values = filtered_df['INDICATOR'].unique()

    print("Distinct values:", distinct_values)

**#Define the two exceptions in INDICATOR where cannot fill 'Units' values**

    exceptions = ['Exports of goods', 'Imports of goods']

**#Fill SCALE with 'Units' if it is blank/NaN and INDICATOR is not in exceptions**

    international_trade_new.loc[
    international_trade_new['SCALE'].isna() & ~international_trade_new['INDICATOR'].isin(exceptions),
    'SCALE'
    ] = 'Units'

**#Save or check result**

    print(international_trade_new['SCALE'].value_counts(dropna=False))


**#Delete XPI behind Export price index in INDEX_TYPE column**

    international_trade_new['INDEX_TYPE'] = international_trade_new['INDEX_TYPE'].str.replace(' \(XPI\)', '', regex=True)

    print(international_trade_new['INDEX_TYPE'].unique())

**#Detect duplicated values**

    international_trade_new.duplicated().sum()

    print(international_trade_new.duplicated(keep='first')) #Marks duplicates after the first occurrence as True (keeps the first as False).

**#Export cleaned dataset to csv file**

    international_trade_new.to_csv('/Users/lygiahan/Downloads/cleaned_data_international_trade.csv', index=False)

**2. CONSOLIDATE SQL QUERIES INTO 1 EXCEL FILE FOR VISUALIZATION**
    
    import pandas as pd
    
    import openpyxl
    
    from google.cloud import bigquery
    
    import glob
    
    import os

**#Initiate Bigquery client**
    
    client = bigquery.Client()

**#Path where .sql files are stored**
    
    queries_path = "queries/*.sql"

**#Output Excel file**
    
    output_file = "/Users/lygiahan/Downloads/international_trade_queries.xlsx"

**#Run queries and export results**
    
    with pd.ExcelWriter(output_file, engine="openpyxl") as writer:
      
      wrote_something = False
      
      for sql_file in glob.glob(queries_path):
          try:
              # Read SQL query
              with open(sql_file, "r") as f:
                  query = f.read().strip()
            
              if not query:
                  print(f"Skipped empty query file: {sql_file}")
                    continue

              # Run query
              df = client.query(query).to_dataframe()

              if df.empty:
                  print(f"Query in {sql_file} returned no data, skipped.")
                  continue

              # Safe sheet name (<=31 chars)
              sheet_name = os.path.basename(sql_file).replace(".sql", "")[:31]
              df.to_excel(writer, sheet_name=sheet_name, index=False)
              print(f"{sql_file} exported to sheet '{sheet_name}'")
              wrote_something = True
          except Exception as e:
              print(f"Query {sql_file} failed: {e}")

      if not wrote_something:
          # Add a dummy sheet if all queries failed
          pd.DataFrame({"Error": ["No queries succeeded"]}).to_excel(writer, sheet_name="Error", index=False)

    print(f"Export finished. File saved at: {output_file}")

# SQL Queries

**A. exports_vs_imports.sql**

        SELECT TR_DIRECTOR, COUNT(DISTINCT COUNTRY) AS No_countries
        
        FROM `data-468104.cleaned_international_trade.data`
        
        GROUP BY 1
        
        ORDER BY 2 DESC;

**B. indicator_country.sql**

       SELECT INDICATOR, STRING_AGG(DISTINCT COUNTRY, '\n' ORDER BY COUNTRY) AS list_of_countries
       
       FROM `data-468104.cleaned_international_trade.data`
       
       GROUP BY INDICATOR
       
       ORDER BY INDICATOR;

**C. trade_frequenct.sql**

        SELECT TR_DIRECTOR, INDICATOR, MAX(FREQUENCY) AS Frequency_results
        
        FROM `data-468104.cleaned_international_trade.data`
        
        GROUP BY 1, 2
        
        ORDER BY 3 DESC;

**D. type_of_trade.sql**

        SELECT INDICATOR, COUNT(DISTINCT COUNTRY) AS No_countries
        
        FROM `data-468104.cleaned_international_trade.data`
        
        GROUP BY 1
        
        ORDER BY No_countries DESC;

**E. type_of_transformation.sql**

        SELECT INDICATOR, COUNT(DISTINCT COUNTRY) AS No_countries
        
        FROM `data-468104.cleaned_international_trade.data`
        
        GROUP BY 1
        
        ORDER BY No_countries DESC;

**F. vietnam.sql**

        SELECT *
        
        FROM `data-468104.cleaned_international_trade.data`
        
        WHERE COUNTRY= 'Vietnam'



