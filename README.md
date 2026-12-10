# Azure Data Engineering – Practical Assignments

This repository documents hands-on assignments completed while learning Microsoft Azure Data Engineering, covering Azure resources, Azure Data Factory pipelines, data movement, and data transformations.

## 1. Azure Portal

Introduction to the Microsoft Azure Portal and its cloud environment.

**Azure Portal Welcome Screen**  
Initial access to the Azure Portal environment.

![Azure Portal](<Azure_portal/1_Azure_Portal_welcome_screen.png>)

## 2. Copy Data – Azure Data Factory

Created and executed an Azure Data Factory Copy Data pipeline, configuring source and sink connections, publishing the pipeline, and working with triggers.

**1. Source and Sink Configuration**  
Overview of the source and destination configured for the Copy Data workflow.

![Source and Sink](<Copy_Data/1_source_and_sink_for_copy_data.png>)

**2. Source File Upload**  
Uploaded the input files used by the Copy Data pipeline.

![Source Files](<Copy_Data/2_uploaded_files_in_source.png>)

**3. Creating the Copy Data Pipeline**  
Created a new pipeline to perform the data transfer.

![Creating Pipeline](<Copy_Data/3_creating_copydatapipeline.png>)

**4. Connecting the Source Dataset**  
Configured the source connection using the required dataset.

![Source Dataset Connection](<Copy_Data/4_connecting_source_to_DS.png>)

**5. Connecting the Sink Dataset**  
Configured the destination dataset for the copied data.

![Sink Dataset Connection](<Copy_Data/5_connection_ds_to_sink.png>)

**6. Pipeline Debug Execution**  
Ran the pipeline in Debug mode to test the configured workflow.

![Debug Execution](<Copy_Data/6_debug_ran_succesfully.png>)

**7. Copy Data Output**  
Verified the data transferred to the destination.

![Copy Data Result](<Copy_Data/7_copydata_result_in_sink.png>)

**8. Publishing the Pipeline**  
Published the configured pipeline in Azure Data Factory.

![Publishing Pipeline](<Copy_Data/8_publishng_piepline.png>)

**9. Creating a Trigger**  
Configured a trigger to automate pipeline execution.

![Trigger Created](<Copy_Data/9_trigger_created.png>)

**10. Trigger Execution**  
Verified the trigger execution.

![Trigger Execution](<Copy_Data/10_trigger_ran.png>)

**11. Pipeline Execution**  
Checked the pipeline run initiated through the configured workflow.

![Pipeline Execution](<Copy_Data/11_pipeline_ran.png>)

**12. Creating a Tumbling Window Trigger**  
Configured a tumbling window trigger for scheduled pipeline execution.

![Tumbling Trigger Created](<Copy_Data/12_tumbtrug_created.png>)

**13. Tumbling Window Trigger Execution**  
Verified the execution of the tumbling window trigger.

![Tumbling Trigger Execution](<Copy_Data/13_tumb_trigger_ran.png>)

## 3. Copy Data – SQL to Blob Storage

Created an EmployeeData table in SQL and configured an Azure Data Factory pipeline to transfer data to Blob Storage.

**1. SQL Database Query Editor**  
Accessed the SQL query editor to prepare the database operations.

![SQL Query Editor](<CopyData_SQL_To_Blob/1_sql_db_queryeditor.png>)

**2. Creating EmployeeData Table**  
Created the EmployeeData table in the SQL database.

![Creating EmployeeData Table](<CopyData_SQL_To_Blob/2_creating_employeedata_table.png>)

**3. Creating the Pipeline**  
Created an Azure Data Factory pipeline for the SQL-to-Blob data transfer.

![Creating Pipeline](<CopyData_SQL_To_Blob/3_creating_pipeline.png>)

**4. Pipeline Execution**  
Executed the pipeline to transfer data from SQL to Blob Storage.

![Pipeline Execution](<CopyData_SQL_To_Blob/4_pipeline_execution.png>)

**5. Verifying the Transferred Data**  
Checked the destination to verify the data transfer.

![Output Verification](<CopyData_SQL_To_Blob/5_verifying.png>)

**6. Data Preview**  
Previewed the output data stored in the destination.

![Data Preview](<CopyData_SQL_To_Blob/6_preview.png>)

## 4. Mapping Data Flows – Data Transformation

Worked with Azure Data Factory Mapping Data Flows to perform filtering, sorting, derived column calculations, column selection, and sink configuration.

### Data Flow 1

**1. Creating a New Pipeline**  
Created the pipeline that will execute the Mapping Data Flow.

![Creating Pipeline](<Data_Flow/1_new_pipeline.png>)

**2. Creating a Data Flow Canvas**  
Opened a new Mapping Data Flow canvas for transformation configuration.

![Data Flow Canvas](<Data_Flow/2_new_df_canvas.png>)

**3. Connecting the Source**  
Configured the source from which the data will be read.

![Connecting Source](<Data_Flow/3_connecting_to_source.png>)

**4. Configuring the Filter Transformation**  
Set up a Filter transformation to apply conditions to incoming records.

![Filter Configuration](<Data_Flow/4_setting_up_filter.png>)

**5. Connecting the Filter Transformation**  
Connected the Filter transformation to the data flow.

![Filter Connection](<Data_Flow/5_filter_connected.png>)

**6. Configuring the Sort Transformation**  
Configured sorting of records by age in descending order.

![Sort by Age Descending](<Data_Flow/6_connecting_a_sort(age descending).png>)

**7. Configuring the Sink**  
Added the destination sink to the data flow.

![Sink Connection](<Data_Flow/7_connecting_a_sink.png>)

**8. Adding the Data Flow Activity**  
Integrated the Mapping Data Flow into the pipeline.

![Adding Data Flow Activity](<Data_Flow/8_adding_df_activity_to_pipeline.png>)

**9. Data Flow Execution**  
Verified the successful execution of the pipeline.

![Data Flow Execution](<Data_Flow/9_df_run_succeeded.png>)

**10. Sink Lineage View**  
Inspected the data flow lineage leading to the sink.

![Sink Lineage View](<Data_Flow/10_sink_lineage_view.png>)

**11. Blob Output Verification**  
Checked the generated output in Blob Storage.

![Blob Output Verification](<Data_Flow/11_verfying_blob_output.png>)

### Data Flow 2

Configured another Mapping Data Flow using Derived Column, Select, and Sort transformations.

**12. Creating a New Data Flow Canvas**  
Created a second Mapping Data Flow for additional transformations.

![New Data Flow Canvas](<Data_Flow/12_creating_new_df_canvas.png>)

**13. Derived Column – Salary Update**  
Configured a Derived Column transformation to update salary values.

![Derived Column Salary Update](<Data_Flow/13_derived_column(salary_update).png>)

**14. Derived Column Data Preview**  
Previewed the output of the derived salary column.

![Derived Column Data Preview](<Data_Flow/14_derived_column(data_preview).png>)

**15. Select Transformation**  
Applied a Select transformation to configure the columns retained in the output.

![Select Transformation](<Data_Flow/15_applying_select.png>)

**16. Sorting by Salary Descending**  
Configured the Sort transformation to arrange records by salary in descending order.

![Sorting by Salary Descending](<Data_Flow/16_sorting_rows(salary_descending).png>)

**17. Sink Configuration**  
Configured the destination for the transformed data.

![Sink Configuration](<Data_Flow/17_setting_up_sink.png>)

**18. Data Flow Activity in Pipeline**  
Added the second Data Flow as an activity within the pipeline.

![Data Flow Activity in Pipeline](<Data_Flow/18_df2_activity_inpipline.png>)

**19. Data Flow Execution**  
Verified the successful execution of the second Data Flow.

![Data Flow Execution](<Data_Flow/19_df2_succeeded.png>)

**20. Sink Verification**  
Verified the output generated by the second Data Flow.

![Sink Verification](<Data_Flow/20_sink_verification.png>)

## 5. Mapping Data Flows – Join Transformations

Created two SQL tables and integrated their data using multiple sources and a Join transformation in Azure Data Factory Mapping Data Flows.

**1. Creating Two SQL Tables**  
Created the two tables required for the data integration exercise.

![Creating Two Tables](<Data_flow_joins/1_creatingTwo_tables.png>)

**2. Configuring the Required Datasets**  
Created and configured the datasets required to access both tables.

![Configuring Datasets](<Data_flow_joins/2_creating_the_required_DSs.png>)

**3. Configuring Two Data Sources**  
Added both source datasets to the Mapping Data Flow.

![Configuring Two Sources](<Data_flow_joins/3_configuring_two-sources_in_DF.png>)

**4. Setting Up the Join Transformation**  
Configured the Join transformation to combine records from both sources.

![Join Transformation](<Data_flow_joins/4_setting_up_the_join.png>)

**5. Select Transformation**  
Applied a Select transformation to configure the columns in the joined output.

![Select Transformation](<Data_flow_joins/5_select_transformation.png>)

**6. Sink Configuration**  
Configured the destination for the joined data.

![Sink Configuration](<Data_flow_joins/6_setting_up_sink.png>)

**7. Data Flow Pipeline**  
Integrated the Join-based Mapping Data Flow into a pipeline.

![Data Flow Pipeline](<Data_flow_joins/7_df_pipeline.png>)

**8. Pipeline Execution**  
Executed the pipeline containing the Join transformation.

![Pipeline Execution](<Data_flow_joins/8_pipeline_execution.png>)

**9. Sink Verification**  
Verified the output generated by the Join transformation.

![Sink Verification](<Data_flow_joins/9_verifying_sink.png>)

## 6. Azure Resource Groups

Created and explored Azure Resource Groups to understand how cloud resources are organised and managed.

**1. Creating a Resource Group**  
Created a Resource Group in the Azure environment.

![Resource Group Created](<Resourse_group/1_Resource_Group_created.png>)

**2. Resource Group Listing**  
Viewed the available Resource Groups in the Azure Portal.

![Resource Group List](<Resourse_group/2_resource_group_list.png>)

**3. Resources Within a Resource Group**  
Inspected the resources associated with the created Resource Group.

![Resources in Resource Group](<Resourse_group/3_Resources_in_Resource_Group.png>)

---
## 7. Slowly Changing Dimension (SCD) Type 1 – Azure Data Factory

Implemented a Slowly Changing Dimension (SCD) Type 1 workflow using Azure Data Factory Mapping Data Flows, Azure Blob Storage, and Azure SQL Database.

The workflow reads source data from Blob Storage, applies row-level operations using the Alter Row transformation, and writes the changes to a SQL database.

**SCD Type 1:** Updates existing records in place by replacing previous attribute values with new values. It does not maintain historical versions of changed records.

### Implementation Workflow

#### 1. Azure Resource and Database Setup

**1. Creating Azure Resources**

Set up the Azure resources required for the SCD Type 1 implementation.

![Creating Azure Resources](SCD_type1_activity/1_creating_resources.png)

**2. Creating the SQL Database Table**

Created the target table in Azure SQL Database to store the incoming data.

![SQL Database Table](SCD_type1_activity/2_created_table_in_sqldb.png)

**3. Uploading Source Data to Blob Storage**

Uploaded the source dataset to an Azure Blob Storage container.

![Source Data in Blob Container](SCD_type1_activity/3_uploaded_data_in_container.png)

#### 2. Source and Destination Configuration

**4. Creating Blob Storage Dataset and Linked Service**

Configured the Blob Storage dataset and linked service to access the source data.

![Blob Dataset and Linked Service](SCD_type1_activity/4_created_the_Blob_DS_and_LS_to_fetch_Data.png)

**5. Creating SQL Dataset and Linked Service**

Configured the SQL dataset and linked service to connect to the target database.

![SQL Dataset and Linked Service](SCD_type1_activity/5_created_SQL_DS_and_LS_to_store_the_chnanges.png)

**6. Connecting the Blob Storage Source**

Connected the configured Blob Storage dataset as the source in the Mapping Data Flow.

![Connecting Blob Source](SCD_type1_activity/6_connecting_to_DS_Blob_from_Source.png)

#### 3. Data Transformation and Pipeline Execution

**7. Configuring the Alter Row Transformation**

Added the Alter Row transformation to define row-level operations for processing changes in the source data.

![Alter Row Transformation](SCD_type1_activity/7_alter_row_actitvity.png)

**8. Connecting the SQL Sink**

Configured the SQL database as the sink to receive the processed data and changes.

![Connecting SQL Sink](SCD_type1_activity/8_connected_to_sink.png)

**9. Initial Pipeline Execution**

Executed the pipeline to process the source data through the configured SCD Type 1 workflow.

![Initial Pipeline Execution](SCD_type1_activity/9_pipeline_ran.png)

**10. Verifying the Database Output**

Checked the target SQL database to verify that the pipeline output was written to the table.

![SQL Database Output](SCD_type1_activity/10_output_is_in_db.png)

#### 4. Testing SCD Type 1 Update Behaviour

**11. Modifying the Source Data**

Changed records in the source dataset to test how the SCD Type 1 workflow handles updated source values.

![Modified Source Data](SCD_type1_activity/11_made_changes_in_source_to_see_scdtype1_execution.png)

**12. Re-executing the Pipeline**

Ran the pipeline again to process the modified source data.

![Second Pipeline Execution](SCD_type1_activity/12_pipeline_ran_again.png)

**13. Verifying SCD Type 1 Execution**

Verified the successful execution of the SCD Type 1 pipeline after modifying the source data.

![SCD Type 1 Execution Success](SCD_type1_activity/13_scdtype1_execution_success.png)

---
## 8. Azure Data Factory – Execute Pipeline, Fail, and Wait Activities

Explored Azure Data Factory control flow activities to understand pipeline orchestration, execution monitoring, failure handling, and execution delays.

### Implementation Workflow

#### 1. Resource Setup

**1. Creating Azure Resources**

Created the resources required for the pipeline activity implementation.

![Creating Resources](Execute_pipeline_fail_and_wait_activity/1_created_resources.png)

#### 2. Pipeline Creation and Execution

**2. Creating and Executing a Pipeline**

Created a pipeline and verified its successful execution before integrating it with another pipeline.

![Pipeline Execution](Execute_pipeline_fail_and_wait_activity/2_made_a_pipeline_it_executed_scuccesfully.png)

**3. Configuring the Execute Pipeline Activity**

Added an Execute Pipeline activity and connected it to the previously created pipeline to enable pipeline-to-pipeline execution.

![Execute Pipeline Activity](Execute_pipeline_fail_and_wait_activity/3_created_execute_pipeline_activity_connected_to_previous_pipeline.png)

**4. Inspecting Execute Pipeline Input**

Used the Debug view to inspect the input configuration of the Execute Pipeline activity.

![Execute Pipeline Input](Execute_pipeline_fail_and_wait_activity/4_execute_pipeline_input_debug.png)

**5. Inspecting Execute Pipeline Output**

Reviewed the activity's debug output to examine the result of the pipeline execution.

![Execute Pipeline Output](Execute_pipeline_fail_and_wait_activity/5_execute_pipeline_output_debug.png)

#### 3. Failure Handling and Wait Activity

**6. Configuring the Fail Activity**

Added a Fail activity to the failure branch to explicitly terminate pipeline execution when the failure path is triggered.

![Fail Activity](Execute_pipeline_fail_and_wait_activity/6_fail_activity_on_failure_branch.png)

**7. Connecting the Wait Activity**

Added a Wait activity to the pipeline workflow to introduce a configurable execution delay.

![Wait Activity](Execute_pipeline_fail_and_wait_activity/7_connecting_wait_activity.png)

**8. Testing Pipeline Failure**

Introduced a failure during pipeline execution to test the Execute Pipeline workflow and observe its failure behaviour.

![Pipeline Failure Testing](Execute_pipeline_fail_and_wait_activity/8_forcefailed_the_pipeline_to_see_if_execute_pipeline_works.png)

---

## 9. Azure Data Factory – Get Metadata Activity

Explored the Get Metadata activity in Azure Data Factory to retrieve information about files and folders in Azure Blob Storage. Used the Child Items field to retrieve the items within the configured Blob location and connected the activity to a Set Variable activity.

### Implementation Workflow

#### 1. Configuring the Get Metadata Activity

**1. Adding Get Metadata to the Pipeline**

Added the Get Metadata activity to an Azure Data Factory pipeline.

![Get Metadata Activity](Get_MetaData/1_loading_get_metadata_in_pipeline.png)

**2. Configuring the Blob Storage Dataset**

Configured the Blob Storage dataset as the source for the Get Metadata activity.

![Configuring Blob Storage](Get_MetaData/2_Setting_up_the_blob.png)

**3. Selecting the Child Items Field**

Selected the Child Items field in the Get Metadata activity to retrieve the items available within the configured Blob location.

![Child Items Field](Get_MetaData/3_field_list_set_to_child_item.png)

#### 2. Connecting the Set Variable Activity

**4. Connecting Get Metadata to Set Variable**

Connected the Get Metadata activity to a Set Variable activity to use the metadata output in the pipeline.

![Connecting Set Variable](Get_MetaData/4_connecting_get_metadata_to_set_variable.png)

**5. Configuring the Variable Expression**

Configured the variable expression to reference the Child Items output from the Get Metadata activity.

![Variable Expression](Get_MetaData/5_setting_variable_expression_for_Child_item.png)

#### 3. Pipeline Execution and Verification

**6. Debug Output**

Executed the pipeline in Debug mode and inspected the activity output to verify the retrieved metadata.

![Get Metadata Debug Output](Get_MetaData/6_debug_output.png)

---

## 10. Azure Data Factory – Incremental Loading Using Watermark

Implemented an incremental data loading pipeline using watermark values to identify and load newly added or updated records. Used Lookup activities to retrieve the previous and latest watermark values, a Copy Data activity to transfer the required records, and a Stored Procedure activity to update the watermark table.

### Implementation Workflow

#### 1. Creating Resources and Database Tables

**1. Creating the Resource Group and Required Azure Resources**

Created the resource group and the Azure resources required for the incremental loading implementation.

![Creating Resources](incremental_loading_with_watermark/1_created_resoure_group_and_resources_needed.png)

**2. Creating the Database and Required Tables**

Created the database and the tables required for the incremental loading pipeline.

![Database and Tables](incremental_loading_with_watermark/2_made_db_and_the_tables_needed.png)

**3. Creating the Person and Watermark Tables**

Created the Person table to store employee records and the Watermark table to maintain the watermark value. Also created a stored procedure for updating the watermark.

![Person and Watermark Tables](incremental_loading_with_watermark/3_created_two_tables_person_table_and_watermark_table_to_do_incremental_loading_and_a_stored_procedure.png)

#### 2. Configuring the Incremental Loading Pipeline

**4. Creating the Old Watermark Lookup Activity**

Added a Lookup activity to retrieve the previously stored watermark value.

![Old Watermark Lookup](incremental_loading_with_watermark/4_made_pipeline_and_lookup_old.png)

**5. Creating the New Watermark Lookup Activity**

Added another Lookup activity to retrieve the latest watermark value from the source.

![New Watermark Lookup](incremental_loading_with_watermark/5_created_lookupnew_activity.png)

**6. Configuring the Copy Data Activity**

Created the Copy Data activity to transfer records falling within the selected watermark range.

![Copy Data Activity](incremental_loading_with_watermark/6_created_copydaata.png)

**7. Configuring the Stored Procedure Activity**

Configured the Stored Procedure activity to update the watermark value after the data loading process.

![Stored Procedure Settings](incremental_loading_with_watermark/7_stored_procedure_settings.png)

#### 3. Execution and Verification

**8. Preparing New Data for Incremental Loading**

Added new records to the source table to test the incremental loading process.

![New Source Data](incremental_loading_with_watermark/8_created_data_to_insert_to_checK_incremental_load.png)

**9. Successful Pipeline Execution**

Executed the incremental loading pipeline and verified successful execution.

![Pipeline Execution](incremental_loading_with_watermark/9_pipeline_ran_successfully.png)

**10. Checking the Output**

Inspected the pipeline output after execution.

![Checking Output](incremental_loading_with_watermark/10_checking-output.png)

**11. Verifying the Target Table**

Verified that the target table received the new records through incremental loading.

![Target Table Updated](incremental_loading_with_watermark/11_table_got_the_new_values.png)

**12. Verifying the Updated Watermark**

Checked the Watermark table to confirm that the watermark value was updated.

![Updated Watermark](incremental_loading_with_watermark/12_watermark_table_updated.png)

---

## 11. Azure Data Factory – Self-hosted Integration Runtime

Explored the Self-hosted Integration Runtime in Azure Data Factory to connect to a locally hosted SQL Server database and transfer data to a cloud Lakehouse destination using a Copy Data activity.

### Implementation Workflow

#### 1. Configuring the Self-hosted Integration Runtime

**1. Creating the SQL Server Dataset and Linked Service**

Created a SQL Server dataset and linked service connected to the locally hosted Integration Runtime and the database created in SQL Server.

![SQL Server Dataset and Linked Service](trying_self_hosted_IR/1_creating_DS_SQL_server_and_LS_which_is_connected_to_local_hosted_Integration_runtime_with_db-created_in_sql_server.png)

#### 2. Creating and Configuring the Pipeline

**2. Creating the Pipeline and Copy Data Activity**

Created an Azure Data Factory pipeline and added a Copy Data activity.

![Pipeline and Copy Data Activity](trying_self_hosted_IR/2_pipeline_created_and_dropped_in_copydata_activity.png)

**3. Configuring the Source with Self-hosted Integration Runtime**

Configured the Copy Data source to connect to the locally hosted SQL Server through the Self-hosted Integration Runtime.

![Source Configuration](trying_self_hosted_IR/3_source_set_to_the_local_IR.png)

**4. Configuring the Cloud Lakehouse Sink**

Configured the destination sink using the cloud Lakehouse dataset.

![Lakehouse Sink Configuration](trying_self_hosted_IR/4_sink_set_to_cloud_lakehouse-dataset.png)

#### 3. Execution and Verification

**5. Successful Pipeline Execution**

Ran the pipeline and verified that the Copy Data activity executed successfully.

![Pipeline Execution](trying_self_hosted_IR/5_pipeline_ran_successfully.png)

**6. Process Logic**

Documented the overall process logic used in the Self-hosted Integration Runtime implementation.

![Process Logic](trying_self_hosted_IR/6_process_logic.png)

---

## 12. Azure Data Factory – If Condition Activity

Implemented an If Condition activity in Azure Data Factory to check whether a given age qualifies as an adult or a minor. Used a pipeline parameter to receive the age dynamically, a variable to store the result, and conditional branches to execute different Set Variable activities based on the condition.

### Implementation Workflow

#### 1. Creating Resources and Configuring the Pipeline

**1. Creating the Resource Group and Data Factory**

Created the required Azure resources, including the Azure Data Factory instance.

![Creating Resources](Using_if_condition/1_created_resource_and_data_factory.png)

**2. Creating the Pipeline and Adding the If Condition Activity**

Created a new pipeline and added the If Condition activity to implement conditional execution.

![If Condition Activity](Using_if_condition/2_created_pipeline_and_dropped_in_if_condition_activity.png)

#### 2. Configuring Dynamic Input and Variables

**3. Creating a Pipeline Parameter**

Created a pipeline parameter to dynamically receive the age value during pipeline execution.

![Pipeline Parameter](Using_if_condition/3_made_parameter_to_recieve_value.png)

**4. Creating a Variable**

Created a pipeline variable to store the result generated by the conditional branches.

![Creating Variable](Using_if_condition/4_created-a_variable_result_to_call_in_if_condition.png)

**5. Configuring the If Condition Expression**

Configured the expression to check whether the provided age is 18 or above.

![If Condition Expression](Using_if_condition/5_expression-used_inside_if-condition.png)

#### 3. Configuring Conditional Branches

**6. Configuring the True Branch – Adult**

Added a Set Variable activity inside the True branch to return the result `Adult` when the age satisfies the condition.

![True Branch](Using_if_condition/5_if_true_set_variable2_gives_result_Adult.png)

**7. Configuring the False Branch – Minor**

Added a Set Variable activity inside the False branch to return the result `Minor` when the age does not satisfy the condition.

![False Branch](Using_if_condition/6_if_false_set_variable3_gives_result-minor.png)

#### 4. Pipeline Execution and Verification

**8. Debugging the Pipeline with Age 20**

Executed the pipeline in Debug mode with the age parameter set to 20.

![Debug with Age 20](Using_if_condition/7_debugging_andrunning_with_age_set_to_20.png)

**9. Verifying the Adult Result**

Verified that the pipeline returned `Adult` through the True branch.

![Adult Output](Using_if_condition/8_output_recieved_as_Adult.png)

**10. Debugging the Pipeline with Age 12**

Executed the pipeline again with the age parameter set to 12 to test the False branch.

![Debug with Age 12](Using_if_condition/9_debugging_and_running_with_age_set_to_12.png)

**11. Verifying the Minor Result**

Verified that the pipeline returned `Minor` through the False branch.

![Minor Output](Using_if_condition/10_output_recieved_as_minor.png)

---

## 13. Connecting Azure Data Lake Storage Gen2 to Databricks – Authentication Methods

Explored different methods of connecting Azure Data Lake Storage Gen2 (ADLS Gen2) with Azure Databricks to access and read files stored in Azure Storage. Implemented authentication using a Storage Account Access Key and a Microsoft Entra ID Service Principal.

### Method 1 – Storage Account Access Key

Configured an ADLS Gen2 storage connection using the Storage Account Access Key, Azure Key Vault, and Azure Databricks.

#### 1. Creating Azure Resources

**1. Creating the Required Resources**

Created the Azure resources required for the ADLS Gen2 and Databricks integration.

![Creating Resources](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/1_create_resources.png)

**2. Creating the Databricks Workspace**

Created an Azure Databricks workspace for the integration.

![Databricks Workspace](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/2_create_workspace_in_databricks.png)

**3. Uploading Data to ADLS Gen2**

Uploaded the required data files into a container inside the ADLS Gen2 storage account.

![Uploading Data](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/3_drop_your_data_in_container_inside_adls_storage-account.png)

**4. Retrieving the ADLS Gen2 File Path**

Retrieved the file path required to access the stored data from Databricks.

![ADLS File Path](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/4_fetching_adls_file_path.png)

#### 2. Configuring Authentication and Access

**5. Retrieving the Storage Account Access Key**

Accessed the storage account to retrieve its access key for authentication.

![Storage Access Key](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/5_getting_the_access_key.png)

**6. Storing the Access Key in Azure Key Vault**

Created a secret in Azure Key Vault and stored the Storage Account Access Key.

![Key Vault Secret](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/6_create_secret_in_key_vault_and_drop_the_access_key_in_it.png)

**7. Assigning Storage Permissions**

Configured the Storage Blob Data Contributor role to provide the required access to the storage account.

![Storage Role Assignment](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/7_create_storage_blob_data_contributor_access.png)

**8. Creating a Databricks Cluster**

Created a Databricks cluster to execute the notebook and access the ADLS Gen2 data.

![Databricks Cluster](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/8_create_cluster_in_databricks.png)

**9. Configuring the Storage Connection**

Configured the authentication settings in Databricks to establish the connection with ADLS Gen2.

![Storage Configuration](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/9_configure.png)

#### 3. Reading Data in Databricks

**10. Reading Data from ADLS Gen2**

Accessed and read the stored data from ADLS Gen2 through the Databricks notebook.

![Reading Data](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_1_Storage_Account_Access_Key/10_read_data.png)

---

### Method 2 – Service Principal Authentication

Explored authentication using a Microsoft Entra ID Service Principal to connect Azure Databricks with ADLS Gen2.

#### 1. Registering an Application

**1. Creating an App Registration in Microsoft Entra ID**

Registered a new application in Microsoft Entra ID to create a Service Principal for authentication.

![App Registration](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_2_Service_Principal/1_new-register_in_app_register_in_Microsoft_entra.png)

**2. Creating a Client Secret**

Generated a client secret for the registered application and retrieved its value for authentication configuration.

![Client Secret](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_2_Service_Principal/2_create_client_secret_and_copy-the_value.png)

#### 2. Assigning Permissions and Configuring Databricks

**3. Assigning a Role to the Application**

Configured a role assignment for the registered application to provide the required permissions to access the storage account.

![Role Assignment](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_2_Service_Principal/3_add_role_assignment-for_the-app.png)

**4. Configuring the Notebook Workflow**

Used a Databricks notebook to configure and demonstrate the Service Principal authentication workflow.

![Notebook Workflow](Connecting-ADLS-Gen2-to-Databricks-3-Methods/Method_2_Service_Principal/4_notebook_workflow.png)

**Author:** Brettlee 