#DAY 10
## SQL table creation in mysql workbench

STEP 1: Open the MySQL workbench and create a connection.
![353527238-797e86be-ad6d-4604-9289-ccee0ed53156](https://github.com/user-attachments/assets/47eed1e8-a000-42d3-a4c5-94a3fd749a49)

STEP 2:Create a database by a name. eg: create database students;
![353528490-b30d6453-d969-4a51-9249-ac8ba73f6d02](https://github.com/user-attachments/assets/249e667f-4bf0-41e4-9d1a-0e41579cf1e9)

STEP 3: Using the command show we can see the created database. eg: show databases;
![353529352-ba492869-1799-4f3c-80fd-ac3a819b9aba](https://github.com/user-attachments/assets/edf749bd-3535-454f-be8a-afa55a8b705f)

STEP 4: Using the created database we are going to create the table in the database. so we are using the command use. eg: use students;
![353530255-82f881d1-7e59-448f-aab9-e87ea4ff6ced](https://github.com/user-attachments/assets/2fa011a2-19c3-4226-ac23-872e97225687)

STEP 5: Create the table name, into the table we are going to insert the data such as id, email, bio, and country. eg: create table biodata( id int primary key auto_increment, email varchar(255) not null unique, bio text, country varchar(255) );

mention the primary id in the id in which the id should be in the form of unique value. email and country as varchar in which variable and character and should be in the 255 letters.
![353532510-d3d7af17-93ba-4148-b1cf-a83f9d2176b9](https://github.com/user-attachments/assets/98dee5ee-3a36-477f-af11-4e179a5f9a0c)

STEP 6: insert the values such as id, email, bio and country into the table. eg:insert into biodata (email,bio,country) values( '[aishu@rathinam.in](mailto:aishu@rathinam.in)', 'bsc DCFS', 'udt' );

![353534233-840335db-8a8f-4306-b7ae-c67d97ba485f](https://github.com/user-attachments/assets/871e881d-aef7-4c8a-9690-2e5d8a84b94b)

STEP 7:select the table to view the table. eg: select * from biodata;
![353534863-7f1e30ce-a157-4249-9b32-3eda757ddd17](https://github.com/user-attachments/assets/469b4eb2-dfe4-4b92-b5de-44e8357f2af7)

STEP 8: To add more students in the table use the command insert. eg: insert into biodata (email,bio,country) values....
![353537538-cea5f561-db5f-456f-85ec-1515f034f0d6](https://github.com/user-attachments/assets/80e2a8eb-adc8-45da-b02b-e2c34e10c5f8)

STEP 9: To select the id and email only use - select id,email from biodata;
![353538147-65268a96-df34-4e48-a258-98a2860a754d](https://github.com/user-attachments/assets/25984e75-1be1-4751-af2c-da6889f52abd)

STEP 10: To select the 2 student detail in the table. eg: select email,id from biodata limit 2;
![353538754-ba281b7e-1dc1-4b9f-b9f4-256cb9dea948](https://github.com/user-attachments/assets/043e11a6-6b3d-4e19-9875-dc475aa846e7)

STEP 11: To select the students in ascending order in the table. eg: select id,email from biodata order by id asc;
![353539377-39e0a877-867f-41c0-9a65-1c079b8f82f0](https://github.com/user-attachments/assets/cff61c84-c526-40e0-aeec-855faa821344)

STEP 12:To select the students in descending order in the table. eg: select id,email from biodata order by id desc;
![353539736-e79b0969-1773-4fa7-bfb9-2bba12b04580](https://github.com/user-attachments/assets/5407703e-9996-49ab-8108-e5b84ade17d6)

STEP 13: To select the specific place use: eg:select id,email from biodata where country='Tamilnadu, cbe';
![353541012-e9772e5d-a0ee-4a2b-9dfc-42a905277890](https://github.com/user-attachments/assets/b39c4846-5f2d-40b6-a95d-799336de859c)

STEP 14: TO select email and id where id >1 and <=1. eg: select id,email from biodata where id>1;
![353541872-6ea0635c-d135-4341-9be5-4e6db87997ec](https://github.com/user-attachments/assets/9075c9f9-2181-436a-99ab-71877db867ac)
select id,email from biodata where id<=1;
![353542079-d1534ef7-edb2-4195-bfe8-a1c3c8b047a8](https://github.com/user-attachments/assets/f3e29430-477c-4e22-b4e5-11a75b8e802f)
