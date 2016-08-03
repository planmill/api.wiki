
Object: Action
Name	Parameters
action.get	Action.Id (optional)
action.delete	Id (required)
action.insert	Fields
action.update	Fields, Id (required)

Object: Account
Name	Parameters
account.get	Account.Id (optional)
account.delete	Id (required)
account.insert	Fields
account.update	Fields, Id (required)

Object: Contact
Name	Parameters
contact.get	Person.Id (optional)
contact.delete	Id (required)
contact.insert	Fields
contact.update	Fields, Id (required)
contact.get photo	PersonId (required)

Object: Document
Name	Parameters
document.get	(use File interface to load the file)

Object: Invoice
Name	Parameters
invoice.get	(use File interface to load the invoice and appendix file)
Invoice.get combine pdf	Id(required)
Invoice.set sent status	Id, action(required)

Object: Opportunity
API 1.0 does not include Opportunity items
Name	Parameters
opportunity.get	Opportunity.Id (optional)
opportunity.delete	Id (required)
opportunity.insert	Fields
opportunity.update	Fields, Id (required)

Object: Request
Name	Parameters
request.get	Request.Id (optional)
request.delete	Id (required)
request.insert	Fields
request.update	Fields, Id (required)
request.get comment	Id (required)
request.get description	Id (required)
request.get history	Id (required)
request.get performers	Id (required)
request.get solution	Id (required)
request.get emails	Id (required)

Object: Contract
API 1.0 does not include Contract items
Name	Parameters
contract.get	Contract.Id (optional)
contract.delete	Id (required)
contract.insert	Fields
contract.update	Fields, Id (required)

Object: Campaign
Name	Parameters
campaign.get	Campaign.Id (optional)
campaign.delete	Id (required)
campaign.insert	Fields
campaign.update	Fields, Id (required)

Object: Product
Name	Parameters
product.get	Product.Id (optional)
product.delete	Id (required)
product.insert	Fields
product.update	Fields, Id (required)

Object: User
Name	Parameters
user.get	Person.Id (optional)
user.insert	Fields
user.update	Fields, Id (required)

Object: Team
Name	Parameters
team.get	Team.Id (optional)
team.delete	Id (required)
team.insert	Fields
team.update	Fields, Id (required)

Object: Competence
Name	Parameters
competence.get	Competence.Id (optional)
competence.delete	Id (required)
competence.insert	Fields
competence.update	Fields, Id (required)

Object: Project
Name	Parameters
project.get	PMVProject.Id (optional)
project.delete	Id (required)
project.insert	Fields
project.update	Fields, Id (required)

Object: Project team
Name	Parameters
teammember.get	project (required)
teammember.delete editors	Id (required), project (required)
teammember.delete members	Id (required), project (required)
teammember.update editors	Id (required), project (required)
teammember.update managers	Id (required), project (required)
teammember.update members	Id (required), project (required)

Object: Task
Name	Parameters
task.get	TaskHierarchy.ProjectId (required), Task.Id (optional)
task.delete	TaskHierarchy.ProjectId (required), Id (required)
task.insert	Fields, TaskHierarchy.ProjectId (required)
task.update	Fields, TaskHierarchy.ProjectId (required), Id (required)

Object: Assignment
Name	Parameters
assignment.get	TaskHierarchy.ProjectId (required), Assignment.Id (optional)
assignment.delete	TaskHierarchy.ProjectId (required), Id (required)
assignment.insert	Fields, TaskHierarchy.ProjectId (required)
assignment.update	Fields, TaskHierarchy.ProjectId (required), Id (required)

Object: Revenue
Name	Parameters
revenue.get	TaskHierarchy.ProjectId (required), InvoicePosition.Id (optional)
revenue.delete	TaskHierarchy.ProjectId (required), Id (required)
revenue.insert	Fields, TaskHierarchy.ProjectId (required)
revenue.update	Fields, TaskHierarchy.ProjectId (required), Id (required)

Object: Sales order
API 1.0 does not include Sales order items
Name	Parameters
salesorder.get	SalesOrder.Id (optional)
salesorder.delete	Id (required)
salesorder.insert	Fields
salesorder.update	Fields, Id (required)

Object: Expense
API 1.0 does not include expense items
Name	Parameters
expense.get	Expense.Id (optional)
expense.delete	Id (required)
expense.insert	Fields
expense.update	Fields, Id (required)

Object: Purchase
Name	Parameters
purchase.get	TaskHierarchy.ProjectId (required), Expense.Id (optional)
purchase.delete	TaskHierarchy.ProjectId (required), Id (required)
purchase.insert	Fields, TaskHierarchy.ProjectId (required)
purchase.update	Fields, TaskHierarchy.ProjectId (required), Id (required)

Object: Timereport
Name	Parameters
timereport.get	More info
(note: uses the time list tab and thus requires access rights for it.)
timereport.insert	Fields
timereport.update	Fields, Id (required)
timereport.delete	Id (required)
timereport.accept	Id (required), project (required)
timereport.unaccept	Id (required), project (required)

Object: Absence
Name	Parameters
absence.get	Task.Id (optional)
absence.delete	Id (required)
absence.insert	Fields
absence.update	Fields, Id (required)

Object: Vacation
Name	Parameters
vacation.get	Vacation.Id (optional), Person.Id (required)
vacation.delete	Id (required)
vacation.insert	Fields
vacation.update	Fields, Id (required)

Object: Work schedules
Name	Parameters
forecast.get week	More info

Server parameters
(Category: System.API) 

Each method is defined only once, not separately for each format. Method name consists of an identifier part and a function part, such as "account.get". Function names like "delete", "insert" and "update" are used often but only "get" has a special purpose; all functions that return structured data must begin with "get" (followed by blank if the name is not just "get") so that API understands what to do with it. 

Method definitions consist of XML format parameters where "module" and "action" are required for all method types. All "get" methods also require a "template" parameter to determine which transformation template to use. Other parameters tend to be optional, and are only used in specific situations. 

Name	Description	Example
category	Module parameter category	Sales management.Actions.Single action.ActionForm
defaults	Default parameter values	Action.Name: Elvis; Action.Type: 2
required	Required fields	Name,Value
template	Conversion XSL file	table.xsl
module	Business module	com.planmill.business.salesmanagement.PMAction
action	Action identifier	1
return	Return value's field name	Action.Id
id	Item ID field (default: Id)	Action.Id
Adding parameter 'System.API.enable filters' with data value as 1 allows API users to use PlanMill user interface filters in API calls and vice versa 

Return values are placed within an element called "return".
