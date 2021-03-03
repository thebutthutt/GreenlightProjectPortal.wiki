# `/projects/*` Endpoints

All endpoints having to do with getting, adding, editing, and removing projects. All these routes will need a JWT token in the request header unless otherwise stated. If a request is made without the proper authentication, the response will send a `401` status response with more detail in the response.

### Possibile Endpoints

 - `/projects`
	 - `GET` Get all projects matching the request parameters. More about request parameters below.
	 - `POST` Submit a new project or proposal
 - `/projects/claim`
	 - `POST` Claim the project/proposal specified in the request for the requesting user. This is how users can take over projects that are not being worked on by anyone anymore, or turn an existing proposal into a project currently being worked on

## `/projects` - GET

> Get all projects, proposals, archived projects matching the criteria specified in the request

### Request Body
The only required parameter is `projectTypes`. Default will show only approved items. Set `showUnapproved` to `true` to show both approved and unapproved. This request will require the user to have site admin permissions. Set `showApproved` to `false` in addition to show only those waiting for approval
```
{
	
	projectTypes: ["proposal","active","archived"],     //at least one
	searchQuery: "search for this",
	tags: ["a", "b", "c", ...], 			    //can be empty
	showUnapproved: true|false,			    //default false (needs admin)
	showApproved: true|false			    //default true
}
```

### Response
All arrays can be empty (if no matches were found)
```
{
	proposals: [...],  //array of proposal objects
	active: [...],     //array of active project
	archived: [...]    //array of archived projects
}
```

## `/projects` - POST

> submit a new project or proposal

### Request Body

Only the first 3 properties are required for all submissions. Other fields may be required on the front-end as needed.
```
{
    isFullProject: true|false,		//false for a proposal
	projectName: "name",
	projectDesc: "description",
	github: "link-here",
	isActive: true|false,
	isRecruiting: true|false,
	groupEmails: ["email", ...],
	sponsorEmails: ["email", ...]
}
```

### Response

If the submission was successful, status will be 200, otherwise, an appropriate error will be returned with a 500 status

