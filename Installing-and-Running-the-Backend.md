## **Installing Spring Tool Suite**

* Install SpringToolSuite from their [website](https://spring.io/tools)
   * If you have issues running the .jar, make sure that you install the latest Java [runtime environment](https://www.java.com/en/download/manual.jsp)
* The download will show up as a tiny Java window on the top-left of your screen.
* Restart your computer once the installation is finished.
* Launch SpringToolSuite4.exe, located in the folder that is extracted from the .jar that you ran from your installation
   * Alternatively, you can simply use the windows search bar to search 'springtoolsuite4'

## **Installing MySQL Workbench**

* You can install MySQL Workbench [here](https://www.mysql.com/products/workbench/)
* After installing, simply set up a local connection, as long as you have MySQL set up on your computer
   * For information regarding that, click [here](https://www.mysql.com/downloads/)
* You'll likely also want to install other MySQL tools, MySQL Server will allow you to run a local instance of the database.

## **Configuring the project in Spring Tool Suite**

* Click File
  * "Open Projects from File System..."
  * Directory
  * Find the location of the DatabaseAPIFolder from the repository that you cloned
  * Click Finish
* Inside the Package Explorer
  * Right-click on the DatabaseAPI
  * "Maven"
  * "Update Project..."
  * Click OK
* Click the "Run" tab
  * "Run configurations"
  * Scroll down on the list until you see "Spring Boot App"
  * Double-click it 
  * Enter a Name at the top
  * On the Project dropdown, choose "DatabaseAPI"
  * "Search..."
  * Click OK
  * Click Apply
  * Click Run

## **Setting up the database**

* Download the TrainingSchema_Final.sql document from the repository
  * Right-click
  * Open with
  * MySQL Workbench
* While in MySQL Workbench
  * Click the yellow lightning symbol

## **SpringBoot application.properties file**
SpringBoot is designed to be _fairly_ configurable and one of the cornerstones of such configurability is the `application.properties` file (located in `DatabaseAPI/src/main/resources/application.properties`).

Here is a basic setup of an `application.properties` file:
```properties
spring.jpa.hibernate.ddl-auto=none
logging.level.org.springframework=ERROR
spring.datasource.url=jdbc:mysql://localhost:3306/fabrication_shop
spring.datasource.platform=mysql
spring.datasource.initialization-mode=always
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.show-sql=false
spring.datasource.username=root
spring.datasource.password=adminadmin
```
`spring.datasource.url`, `spring.datasource.username`, and `spring.datasource.password` should all be changed accordingly to match your information (this file, for example, is for locally testing the application, using a local MySQL database).