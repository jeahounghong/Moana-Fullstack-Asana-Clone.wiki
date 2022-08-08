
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
      tasks: {
         34: {
            id: 34,
            owner_id: 105,
            owner_type: 'project',
            title: 'Field Report Template',
            description: '',
            due_date: null,
            complete: false,
            attached_files: 'FR_template.pdf'
         }
         ...
      }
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
   }
   ui: {
      loading: true/false,
      modal: true/false
   },
   session: {currentUserId: 45}
}
```