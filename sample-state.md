
## Project Show-Page
```js
{
    entities: {
       project: {
          id: 105,
          title: 'CEN 304: 45 Sullivan Street',
          tasks: [34, 56, 57, 60],
          sections: [41, 45, 56]
       },
       sections: {
          41: {
             id: 41,
             name: 'Field Reports',
             tasks: [35, 36, 39]
          },
          45: {
             id: 45,
             name: 'Inspections',
             tasks: [50]
          },
          56: {
             id: 56,
             name: 'Email Correspondence',
             tasks: [58,59]
          }
       }
        tasks: {

            // tasks 34,56,57,60 are project tasks
            34: {
                id: 34,
                ownerId: 105,
                ownerType: 'project',
                title: 'Field Report Template',
                dueDate: null,
                complete: false,
            },
            ... //56,57
            60: {
                id: 60,
                ownerId: 105,
                ownerType: 'project',
                title: 'Additional Resources',
                dueDate: null,
                complete: false,
            },

            // (35,36,39) Tasks for Field Reports section
            35: {
                id: 35,
                ownerId: 41,
                ownerType: 'section',
                title: 'Section task #1',
                dueDate: null,
                complete: false,
            },
            ...
            // (50) Tasks for Inspections
            50: {
                id: 50,
                ownerId: 45,
                ownerType: 'section',
                title: 'Inspection Task',
                dueDate: null,
                complete: false,
            },
            // (58,59) Tasks for Email Correspondence
            58: {
                id: 58,
                ownerId: 56,
                ownerType: 'section',
                title: 'Additional Resources',
                dueDate: 12/08/22,
                complete: false,
            },
            ...
            // sub-tasks
            97: {
                id: 97,
                ownerId: 56,
                ownerType: 'task',
                title: 'sub-tasks',
                dueDate: 12/11/22,
                complete: true
            },
        }

        taskDetail: {
            id: 97,
            ownerId: 56,
            ownerType: 'task',
            title: 'sub-tasks',
            dueDate: 12/11/22,
            complete: true,
            attachedFile: 'sub-task-file.pdf',
            comments: [43,45]
        }

        comments: {
            // comments to be shown in a task modal
            43: {
                id: 43,
                authorId: 56,
                taskId: 97,
                body: 'Comment 1',
                attachedFiles: null,
                likes: [4]
            },
            45: {
                id: 45,
                authorId: 57,
                taskId: 97,
                body: 'Comment 1',
                attachedFiles: null,
                likes: []
            },
        }

        likes: {
            4: {
                id: 4,
                commentId: 43,
                likerId: 97
            },
        }

    },
    ui: {
       loading: true/false,
       modal: true/false
    },
    errors: {
       login: ["Invalid credentials"]
    },
    session: {currentUserId: 45}
 }
```