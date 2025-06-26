### All of the frontend functionality is focused to the 'src' folder -- all other files apart from the .env are generated through 'Create-react-app' ###

For the frontend to point correctly to the backend routes, you need a '.env' file in the root directory of the frontend app containing the following line:

> REACT_APP_API_URL=http://localhost:4000

_____

### Components ###
__Contains all the components used in 'App.tsx'__

> * AddEmployee.tsx -- Pop-up component for adding new employee.
> * ConfirmDialog.tsx -- Pop-up component for confirming deletion of employees.
> * EmployeeHeader.tsx -- Header table wrapper for the employee directory list.
> * EmployeeRow.tsx -- Table row wrapper for the employee directory list items.
_____


### Services ###
__Contains the services accessed by the frontend, in order to communicate with the backend routers. Based on module 'axios'__

> * employeeService.ts -- Contains the services called by the frontend to communicate with the backend routers.
> > * fetchAllEmployees() -- Requests a list of all employees.
> > * searchEmployees(query: String) -- Requests a list of employees matching the search query
> > * createEmployee(newEmployee: Omit<Employee, 'id'>) -- Requests to create an employee with the provided 'newEmployee' data.
> > * deleteEmployees(query: readonly Employee['id'][]) -- Requests to delete all employees whose ids exist in the provided query array.
_____


### Types ###
__Contains typing relevant to the frontend app__

* Employee.ts -- Typing relevant ot the frontend Employee object.
> * type Employee = {
	id: number;
	name: string;
	surname: string;
	email: string;
};

_____


### Utils ###
__Contains utility functions, and styling options, relevant to the frontend__

* constants.ts -- contains styling options for custom styled materialUI components.
_____


### App.tsx ###
__The main frontend application page. Also controls frontend state__

_____
