- Class Name: User  
Responsibility: Stores core information for a user account (signup date, first name, last name, email, userID).  
Collaborators: None yet

- Class Name: Owner  
Responsibility: Stores core information for a owner user account  
Collaborators: employees, vehicles, inventory

- Class Name: Employee  
Responsibility: Stores core information for an employee user account  
Collaborators: vehicles, inventory, EmployeeRoster

- Class Name: Customer  
Responsibility: Stores core information for a customer user account  
Collaborators: vehicles, inventory

- Class Name: Vehicle  
Responsibility: Includes identifying characteristics for an individual vehicle (make, model, color, model year, VIN, options, vehicleID)  
Collaborators: Inventory

- Class Name: Inventory  
Responsibility: Singleton class for tracking dealership vehicle inventory  
Collaborators: Vehicle

- Class Name: EmployeeRoster  
Responsibility: Singleton class for tracking employees  
Collaborators: Owner, Employee