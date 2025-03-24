# Exam Creation Data Flow

This page describes the data flow process for creating exams in GradeFalcon OMR system.

## Bubble Sheet Generation and Exam Creation Flow

The diagram below illustrates the process flow from generating a custom bubble sheet to saving the exam in the database.

```mermaid
flowchart TD
    subgraph Frontend
        A[Web UI] --> B[Request Custom Bubble Sheet]
        J[Input Answers] --> K[Save Exam]
    end
    
    subgraph Backend
        C[generateCustomBubbleSheet]
        D[templateGenerator.js]
        E[templateCache]
        L[saveQuestions]
        M[PostgreSQL DB]
    end
    
    B --> C
    C --> D
    D --> |Generate LaTeX & PDF| C
    D --> |Generate JSON Template| C
    C --> |Store Template & PDF| E
    C --> |Return Template ID| F[Response with Resource ID]
    F --> G[Download PDF]
    G --> H[Print Bubble Sheet]
    K --> L
    L --> |Extract Template by ID| E
    L --> |Store Exam Data & Template| M
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style M fill:#bfb,stroke:#333,stroke-width:2px
```

## Detailed Process Description

### 1. Custom Bubble Sheet Generation

1. The instructor requests a custom bubble sheet from the frontend, specifying:
   - Number of questions
   - Number of options per question
   - Course ID
   - Exam title
   - Class ID

2. The `generateCustomBubbleSheet` function in `examController.js` processes this request:
   - It imports functions from `templateGenerator.js`
   - Calculates question distribution
   - Generates both LaTeX document (for PDF) and JSON template (for OMR scanner)
   - Compiles the LaTeX to create a PDF

3. Both the PDF and JSON template are stored in an in-memory cache (`templateCache`):
   - A unique resource ID (templateId) is generated
   - The cache entry includes:
     - JSON template
     - Path to the PDF file
     - Timestamp
     - Course ID, exam title, class ID
     - User ID

4. The resource ID is returned to the frontend in the response header

### 2. Saving Exam with Answers

1. The instructor inputs answers and other exam details in the frontend
2. When saving the exam, the frontend sends:
   - Questions with answers
   - Class ID, exam title
   - Template ID (referring to the cached template)
   - Other exam parameters

3. The `saveQuestions` function in `examController.js` handles this request:
   - It retrieves the template from cache using the template ID
   - Extracts the JSON template
   - Saves the exam details, template, and answers to the PostgreSQL database

### Cache Management

- Templates are cached with a 2-hour expiration time
- A cleanup process runs every 15 minutes to remove expired templates
- When a template is used in a saved exam, it's stored permanently in the database

## Code Examples

### Template Caching

```javascript
// Store in cache with timestamp and other metadata
templateCache.set(templateId, {
  template: jsonTemplate,
  pdfPath: pdfFilePath,
  timestamp: Date.now(),
  courseId,
  examTitle,
  classId,
  userId
});
```

### Template Retrieval and Storage

```javascript
// During saveQuestions
if (templateId && templateCache.has(templateId)) {
  // Get template from cache
  const templateData = templateCache.get(templateId).template.pages;
  // Convert to JSON string for database storage
  templateFile = JSON.stringify(templateData);
}

// Save to database
await pool.query(
  "INSERT INTO exam (class_id, exam_title, total_questions, total_marks, exam_max_appeals, template, template_file, viewing_options) VALUES ($1, $2, $3, $4, $5, $6, $7::JSONB, $8) RETURNING exam_id",
  [classID, examTitle, numQuestions, totalMarks, maxAppeals, template, templateFile, options]
);
``` 