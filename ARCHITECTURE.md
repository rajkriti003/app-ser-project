# Architecture Diagram

```text
                 SMART TASK MANAGEMENT SYSTEM
                            |
                     Single index.html
                            |
             +--------------+--------------+
             |              |              |
            HTML           CSS        JavaScript
             |              |              |
             |        Responsive UI      App Logic
             |                             |
             +-----------------------------+
                            |
                     Task Management
                            |
               +------------+------------+
               |            |            |
              Add          Edit        Delete
               |
               +------------+
                            |
                       Task Status
                    +-------+-------+
                    |               |
                 Pending        Completed
                            |
                            v
                       LocalStorage
                            |
                            v
                         Browser

                            +

                   Smart Task Assistant
                            |
              +-------------+-------------+
              |             |             |
           Priority       Due Date     Category
              |             |             |
              +-------------+-------------+
                            |
                            v
                    Smart Suggestions
```

## Design Decision

The application intentionally uses a single `index.html` file to keep the implementation simple, portable, and easy to explain during a beginner-level assessment.
