# Exam Processing Flow

This page describes the data flow for processing scanned exam papers in the GradeFalcon OMR system.

## Exam Scanning and Grading Process

The following diagram illustrates the end-to-end flow from scanning completed exams to viewing results.

```mermaid
flowchart TD
    subgraph Instructor
        A[Upload Scanned Exams]
        R[Review & Modify Results]
        M[View Results]
    end
    
    subgraph Backend
        B[uploadExam Function]
        C[callOMR Function]
        N[saveResults Function]
        P[Fetch Template]
        Q[Generate Evaluation]
    end
    
    subgraph OMR Service
        D[PDF to Images]
        E[Image Preprocessing]
        F[split_pdf Endpoint]
        G[process Endpoint]
        H[Bubble Detection]
        I[Student ID Recognition]
        J[Answer Extraction]
        K[Score Calculation]
        L[Generate Results]
        O[student_scores Endpoint]
    end
    
    subgraph Storage
        S[(Cassandra DB)]
        T[(PostgreSQL DB)]
    end
    
    A --> B
    B --> F
    F --> D
    D --> E
    E --> |300ppi PNG Images| F
    
    C --> P
    C --> Q
    P --> |Template JSON| C
    Q --> |Evaluation JSON| C
    C --> G
    
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    
    L --> |Store Images with UUID| S
    L --> |Generate Student Results JSON| L
    
    O --> |Student Scores| R
    R --> N
    N --> |Save Final Results| T
    T --> M
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style R fill:#f9f,stroke:#333,stroke-width:2px
    style L fill:#bbf,stroke:#333,stroke-width:2px
    style S fill:#bfb,stroke:#333,stroke-width:2px
    style T fill:#bfb,stroke:#333,stroke-width:2px
    style M fill:#f9f,stroke:#333,stroke-width:2px
```

## Detailed Process Description

### 1. PDF Upload and Image Conversion

1. The instructor uploads scanned exam papers (PDF format) through the frontend interface
2. The `uploadExam` function in the backend receives the PDF and sends it to the OMR worker service
3. The OMR worker's `split_pdf` endpoint processes the PDF:
   - Converts PDF to high-resolution (300ppi) PNG images
   - Checks page orientation (front/back, up/down)
   - Crops and adjusts images as needed
   - Organizes images into page_1 and page_2 directories
4. Processed images are stored temporarily in the OMR worker's filesystem

### 2. Template and Evaluation Preparation

1. The backend prepares for exam processing:
   - Fetches the JSON template from the database matching the exam ID
   - Generates evaluation JSON containing answer key and marking schemes
2. The `callOMR` function compiles these resources and sends them to the OMR worker's `process` endpoint

### 3. OMR Processing

The OMR service performs comprehensive image analysis:

1. Bubble detection on each processed image
2. Student ID recognition from the ID field
3. Answer extraction based on detected marks
4. Score calculation by comparing answers to the answer key
5. Generation of results with detailed information

### 4. Result Storage and Review

1. For each student's completed exam:
   - Original and marked images are stored in Cassandra DB with generated UUIDs as keys
   - A student results JSON file is generated combining data from all pages
   - The file includes student ID, score, chosen answers, and image UUIDs
2. Results are made available through the `student_scores` endpoint
3. The instructor can review and modify results before final submission
4. The `saveResults` function stores the final data in the PostgreSQL database

## Technical Implementation Details

### PDF to Image Conversion

```python
# In pdf_to_images.py
def pdf_to_images(input_dir, output_dir, double_pages=False):
    # Convert PDF pages to high-resolution images (300ppi)
    # Process orientation and organize into page directories
    # ...
```

### OMR API Process Workflow

```python
@app.route('/process/<exam_id>', methods=['POST'])
def process_omr(exam_id):
    # Get template and evaluation data from request
    data = request.get_json()
    templates = data.get('templates')
    evaluation_json = data.get('evaluation_json')
    
    # Save templates and evaluation files
    save_template(input_dir, templates)
    save_evaluation(input_dir, evaluation_json)
    
    # Process images with OMRChecker
    subprocess.run(["python3", "OMRChecker/main.py", "--inputDir", input_dir, "--outputDir", out_dir])
    
    # Process results and store images in Cassandra
    process_results_and_store_images(exam_id)
    # ...
```

### Image Storage in Cassandra

```python
def process_results_and_store_images(exam_id):
    # ...
    # Store images to Cassandra with UUID
    if os.path.exists(front_original_path):
        front_original_uuid = cassandra_client.store_image(front_original_path)
    
    if os.path.exists(front_results_path):
        front_results_uuid = cassandra_client.store_image(front_results_path)
    # ...
```

### Results Integration and Storage

```javascript
// Save final results to PostgreSQL
const saveResults = async (req, res, next) => {
  const { studentScores, exam_id } = req.body;
  
  for (const student of studentScores) {
    // Check if record exists and update/insert accordingly
    // Store grade, chosen_answers, and image_uuids
  }
  
  // Update exam status
  await pool.query("UPDATE exam SET graded = true WHERE exam_id = $1", [exam_id]);
}
``` 