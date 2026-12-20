# CS-340 Module Eight Journal

### Writing code I can reuse

I try to give each part of my code one job and use names that make it easy to follow. In Project One, I put the database operations in a separate Python CRUD module. When I built the dashboard in Project Two, I reused that module to pull records from MongoDB for the widgets. This saved me from repeating the database code and gave me one place to make updates. I could use the same module in an inventory app by adapting it to work with product records.

### Solving a client’s problem

For Grazioso Salvare I started with what the staff needed to find and worked backward to decide which data fields and filters would help them. In earlier assignments, I could focus on whether one function worked. For this project, I had to think through what happened from the moment someone selected a filter to the moment the matching records appeared. For another client, I would write down their most common tasks, use those tasks to decide how to organize the data and test my queries with sample records where I already know what should come back.

### Why this work matters

Computer scientists build tools that help people solve problems and make decisions with data. The dashboard helps Grazioso Salvare staff narrow down which shelter dogs meet their rescue criteria. That saves them time searching through records and gives them more time to review the dogs that could be a good fit for training.
