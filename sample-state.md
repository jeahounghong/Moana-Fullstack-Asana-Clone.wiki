
## Project Show-Page
```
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
                owner_id: 105,
                owner_type: 'project',
                title: 'Field Report Template',
                due_date: null,
                complete: false,
            },
            ... //56,57
            60: {
                id: 60,
                owner_id: 105,
                owner_type: 'project',
                title: 'Additional Resources',
                due_date: null,
                complete: false,
            }

            // (35,36,39) Tasks for Field Reports section
            35: {
                id: 35,
                owner_id: 41,
                owner_type: 'section',
                title: 'Section task #1',
                due_date: null,
                complete: false,
            }
            ...
            // (50) Tasks for Inspections
            50: {
                id: 50,
                owner_id: 45,
                owner_type: 'section',
                title: 'Inspection Task',
                due_date: null,
                complete: false,
            }
            // (58,59) Tasks for Email Correspondence
            58: {
                id: 58,
                owner_id: 56,
                owner_type: 'section',
                title: 'Additional Resources',
                due_date: 12/08/22,
                complete: false,
            }
            ...
            // sub-tasks
            97: {
                id: 97,
                owner_id: 56,
                owner_type: 'task',
                title: 'sub-tasks',
                due-date: 12/11/22,
                complete: true
            }
        }

        taskDetail: {
            id: 97,
            owner_id: 56,
            owner_type: 'task',
            title: 'sub-tasks',
            due-date: 12/11/22,
            complete: true,
            attached_file: 'sub-task-file.pdf',
            comments: [43,45]
        }

        comments: {
            // comments to be shown in a task modal
            43: {
                id: 43,
                author_id: 56,
                task_id: 97,
                body: 'Comment 1',
                attached_files: null,
                likes: [4]
            }
            45: {
                id: 45,
                author_id: 57,
                task_id: 97,
                body: 'Comment 1',
                attached_files: null,
                likes: []
            }
        }

        likes: {
            4: {
                id: 4,
                comment_id: 43,
                liker_id: 97
            }
        }

    }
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