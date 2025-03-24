# OMR Service Architecture

This page provides detailed information about the OMR (Optical Mark Recognition) service architecture in the GradeFalcon system.

## Overview

The OMR service is a critical component in the GradeFalcon system that processes scanned exam papers, recognizes student answers, and calculates scores. It is implemented as a separate microservice with its own API endpoints and processing pipeline.

```mermaid
flowchart TD
    subgraph API Layer
        A[split_pdf API]
        B[process API]
        C[student_scores API]
    end
    
    subgraph Processing Pipeline
        D[PDF to Image Converter]
        E[OMRChecker Core]
        F[Image Preprocessor]
        G[Corner Marker Detector]
        H[Bubble Detector]
        I[Answer Extractor]
        J[Score Calculator]
        K[Result Generator]
    end
    
    subgraph Storage
        L[File System]
        M[Cassandra DB]
    end
    
    A --> D
    D --> F
    B --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> M
    K --> L
    C --> L
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style M fill:#bfb,stroke:#333,stroke-width:2px
```

## Key Components

### API Endpoints

- **split_pdf API**: 
  - Handles PDF uploads
  - Converts PDFs to images
  - Organizes images by page type
  - Return: Processing status

- **process API**: 
  - Takes template and evaluation JSON
  - Triggers the OMR processing pipeline
  - Return: Processing status

- **student_scores API**:
  - Retrieves processed student scores
  - Return: Complete result set with scores and image references

### Processing Pipeline

- **PDF to Image Converter**:
  - Converts PDF files to high-resolution PNG images (300ppi)
  - Handles single/double-sided exams
  - Detects and corrects page orientation

- **OMRChecker Core**:
  - Main processing engine for bubble detection
  - Configurable via JSON configuration files

- **Image Preprocessor**:
  - Adjusts image contrast and brightness
  - Removes noise
  - Normalizes image for processing

- **Corner Marker Detector**:
  - Identifies corner markers (QR codes)
  - Determines page orientation and alignment

- **Bubble Detector**:
  - Detects filled bubbles based on template locations
  - Implements thresholding algorithms for mark detection

- **Answer Extractor**:
  - Maps detected marks to corresponding answers
  - Extracts student ID information

- **Score Calculator**:
  - Compares student answers with answer key
  - Applies custom marking schemes
  - Calculates total scores

- **Result Generator**:
  - Creates processed output images
  - Generates comprehensive result JSON
  - Stores images in Cassandra with UUID references

### Storage Components

- **File System**:
  - Temporary storage for input/output files
  - Organized by exam ID and page number
  - Automatic cleanup of expired files (configurable expiry)

- **Cassandra Database**:
  - Stores processed images (original and marked)
  - UUID-based image retrieval system
  - Optimized for image storage and retrieval

## Technical Implementation

The OMR service is implemented using Python with Flask for the REST API, leveraging computer vision libraries for image processing:

```python
from flask import Flask, request, jsonify
import subprocess
import os
import json
import uuid
from pdf_to_images import pdf_to_images
from cassandra_client import CassandraClient

app = Flask(__name__)
cassandra_client = CassandraClient()

# API endpoints
@app.route('/split_pdf', methods=['POST'])
def split_pdf():
    # Process PDF files
    # ...

@app.route('/process/<exam_id>', methods=['POST'])
def process_omr(exam_id):
    # Process OMR for specific exam
    # ...

@app.route('/student_scores', methods=['GET'])
def get_student_scores():
    # Get processed student scores
    # ...
```

### Key Processing Functions

#### PDF to Images Conversion

```python
def pdf_to_images(input_dir, output_dir, double_pages=False):
    """
    Convert PDF files to images with appropriate processing
    Parameters:
    - input_dir: Directory containing PDF files
    - output_dir: Directory to store resulting images
    - double_pages: Whether PDFs are double-sided
    """
    # Implementation details...
```

#### Process Results and Store Images

```python
def process_results_and_store_images(exam_id):
    """
    Process OMR results and store images in Cassandra
    Parameters:
    - exam_id: Unique exam identifier
    """
    # Process each student's results
    # Store images in Cassandra with UUIDs
    # Generate comprehensive result JSON
```

## Integration Points

The OMR service integrates with the main GradeFalcon system via REST API calls:

1. **Backend to OMR Service**:
   - PDF upload (split_pdf endpoint)
   - Processing request with templates (process endpoint)

2. **OMR Service to Backend**:
   - Student scores with image references (student_scores endpoint)

3. **Storage Integration**:
   - Images stored in Cassandra DB
   - Results stored temporarily in file system before final persistence

## Deployment Considerations

- The OMR service runs as a separate Docker container
- Uses CPU-optimized image processing algorithms
- File cleanup mechanisms to manage disk usage
- Configurable processing parameters for different types of exams

## Error Handling and Monitoring

- Comprehensive logging for debugging
- Error tracking for failed processing
- Monitoring of processing times and success rates
- Input validation to prevent processing errors 