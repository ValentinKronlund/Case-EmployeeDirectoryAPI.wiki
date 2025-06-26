
### Data ###
__Contains files related to data, storage, and distribution within the app.__


* employeeStore.ts - A store containing functions for accessing and managing data in the database.
> * seedEmployees() -- Clears the backend local storage, and seeds it with a new iteration of mock data.
> * initStorage() -- Initialises 'employees' data in local storage database, if none already exists.
> * getAllEmployees() -- Calls 'initStorage()', then fetches 'employees' data from database.
> * searchEmployees(query: string) -- Calls 'getAllEmployees()', then filters through the results to match search query.
> * addEmployee(employee: Employee) -- Adds a new 'employee' to the database list 'employees'.
> * deleteEmployees(ids: number[]) -- Removes 'employees' with ids matching the passed 'ids' argument from database.


* mockDb.ts - Contains mock data for the Employee Directory.
> * employees: Employee[] -- Mock data of employees.

_____

### Routes ###
__Contains files related to API routing__

* employees.ts - Router for 'GET' requests to fetch employees && 'POST' request to add new employee. (Base URL: /api/employees)
> * 'GET' (query? string) -- Fetches employees matching the query string. If no query is provided, fetches all employees.
> * 'POST' (body: newEmployee) -- Requests to add the 'newEmployee' provided in the request body to the database. (req.body.newEmployee)

* deleteEmployees.ts - Router for 'POST' request to delete multiple employees. (Base URL: /api/deleteEmployees)
> * 'POST' (body: ids) -- Requests to delete all employees provided in list of identification numbers. (ids: number[])

* utils - Folder for utility functions used by the routers.
> * validation.ts - Contains validation logic for the routers.
> > * isValidEmployee(Partial: Omit<Employee, 'id'>) -- Validates if the employee data provided is valid.
> > * emailAlreadyExists(employees: Employee[], email: string) -- Checks list of employees to see if the provided email is already in use.
> > * isValidIdsArray(ids: Employee['id'][]) -- Checks to see that the array of employee ids passed is valid.

_____

### Tests ###
__Contains files related to router testing__
* employees.test.ts -- Contains all unit tests for the 'employees' router.
* deleteEmployees.test.ts -- Contains all unit tests for the 'deleteEmployees' router.


### Types ###
__Contains typing for the backend__
* Employee.ts -- Contains the typing relevant to the Employee object
> * type Employee = {
	id: number;
	name: string;
	surname: string;
	email: string;
};