# Image Processing API

A FastAPI-based service for processing fashion images and generating AI-powered prompts using OpenAI's GPT-4 Vision model.

## 🚀 Features

- **Image Analysis**: Automatically analyzes fashion images to detect clothing details, gender, and style
- **Background Suggestions**: AI-powered background recommendations for fashion photography
- **Batch Processing**: Process multiple images from ZIP files with organized folder structures
- **Comprehensive Logging**: Detailed logging for debugging and monitoring
- **n8n Integration**: CORS-enabled for seamless workflow automation
- **Retry Logic**: Built-in retry mechanisms with exponential backoff for API reliability

## 🛠️ Technology Stack

- **Backend**: FastAPI (Python)
- **AI Model**: OpenAI GPT-4 Vision (gpt-4o-mini)
- **Image Processing**: PIL (Python Imaging Library)
- **Server**: Uvicorn ASGI server
- **Logging**: Python logging with file rotation

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key
- Internet connection for API calls

## 🚀 Installation

1. **Clone or download the project files**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure OpenAI API Key**:
   
   **Option A: Environment Variable (Recommended)**
   ```bash
   # Create a .env file in your project directory
   cp env.example .env
   
   # Edit .env file and add your actual API key
   OPENAI_API_KEY=your-actual-openai-api-key-here
   ```
   
   **Option B: Direct Code Edit**
   - Open `app.py`
   - Replace the `OPENAI_API_KEY` variable with your actual API key:
   ```python
   OPENAI_API_KEY = "your-actual-openai-api-key-here"
   ```

## 🏃‍♂️ Running the API

### Development Mode
```bash
python app.py
```

### Production Mode
```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`

## 📚 API Endpoints

### Root Endpoint
- **GET** `/` - API information and available endpoints

### Health Check
- **GET** `/health` - Service health status

### Image Processing
- **POST** `/process-images` - Process uploaded ZIP file containing fashion images

## 🔧 Usage

### Processing Images

1. **Prepare your images**:
   - Organize images in folders (each folder represents one outfit)
   - Name folders descriptively
   - Include multiple angles of the same outfit for better analysis
   - Prioritize MODEL images by naming them with "MODEL" in the filename

2. **Create a ZIP file**:
   - Zip your image folders
   - Ensure the ZIP contains image files (.jpg, .png, .jpeg)

3. **Upload and process**:
   ```bash
   curl -X POST "http://localhost:8000/process-images" \
        -H "Content-Type: multipart/form-data" \
        -F "file=@your_images.zip"
   ```

### Response Format

```json
{
  "success": true,
  "message": "Successfully processed 3 folders",
  "data": {
    "total_folders": 3,
    "results": [
      {
        "folder_id": "outfit_001",
        "description": "Wearing a blue slim fit crop top with ribbed texture, paired with high-waisted blue jeans with distressed details",
        "background_suggestion": "Urban Street_women",
        "gender": "Women",
        "text": "Wearing a blue slim fit crop top with ribbed texture, paired with high-waisted blue jeans with distressed details, in a modern urban street setting with clean architecture and natural lighting",
        "style_image": "Urban Street"
      }
    ],
    "processing_time": "12.345s",
    "request_id": "a1b2c3d4"
  }
}
```

## 📁 File Structure

```
├── app.py                 # Main FastAPI application
├── requirements.txt       # Python dependencies
├── promptlib.json        # Prompt library for backgrounds
├── Genderfile.json       # Gender-specific configurations
└── README.md            # This file
```

## 🔍 How It Works

1. **Image Upload**: Accepts ZIP files containing organized image folders
2. **Gender Detection**: Uses AI to detect the gender of the person in the image
3. **Background Analysis**: Analyzes fashion style and suggests appropriate backgrounds
4. **Description Generation**: Creates comprehensive clothing descriptions
5. **Prompt Generation**: Combines descriptions with background prompts
6. **Result Compilation**: Returns organized results for each folder

## 🎯 Background Options

The API includes 40+ pre-configured background options including:
- Urban settings (streets, plazas, sidewalks)
- Indoor spaces (hotels, offices, cafes)
- Natural environments (gardens, beaches, courtyards)
- Modern architectural spaces

## 📊 Logging

The API provides comprehensive logging:
- **Console output**: INFO level and above
- **File logging**: DEBUG level with rotation (10MB files, 5 backups)
- **Error logging**: Separate error log file
- **Request tracking**: Unique request IDs for debugging

## 🔒 Security Notes

- **CORS**: Configured for n8n integration (currently allows all origins)
- **API Keys**: Store OpenAI API keys securely in production
- **File Uploads**: Validates file types and handles temporary storage

## 🚨 Error Handling

- **Rate Limiting**: Automatic retry with exponential backoff
- **File Validation**: Checks for valid ZIP files and image formats
- **API Failures**: Graceful degradation with detailed error messages
- **Timeout Handling**: Configurable retry limits

## 🔧 Configuration

### Environment Variables
- `OPENAI_API_KEY`: Your OpenAI API key

**Setting up environment variables:**
```bash
# Copy the example file
cp env.example .env

# Edit .env with your actual API key
nano .env  # or use any text editor

# The file should contain:
OPENAI_API_KEY=sk-proj-your-actual-key-here
```

**For production deployment:**
- Set environment variables in your hosting platform
- Never commit .env files to version control
- Use platform-specific secret management tools

### File Paths
- `PROMPT_LIBRARY_FILE`: Path to prompt library JSON
- `GENDER_FILE`: Path to gender configuration JSON

## 📈 Performance

- **Image Optimization**: Automatic resizing and compression
- **Batch Processing**: Efficient handling of multiple images
- **Memory Management**: Temporary file cleanup
- **Concurrent Processing**: FastAPI async support

## 🤝 Integration

### n8n Workflow
This API is designed to work seamlessly with n8n:
- CORS enabled for cross-origin requests
- Structured JSON responses
- Error handling compatible with workflow nodes

### Other Platforms
- Can be integrated with any HTTP client
- Supports standard multipart form uploads
- Returns consistent JSON responses

## 🐛 Troubleshooting

### Common Issues

1. **OpenAI API Errors**:
   - Check API key validity
   - Verify account has sufficient credits
   - Check rate limiting

2. **Image Processing Errors**:
   - Ensure images are valid formats (.jpg, .png, .jpeg)
   - Check image file integrity
   - Verify ZIP file structure

3. **Memory Issues**:
   - Large ZIP files may require more memory
   - Check available disk space for temporary files

### Debug Mode
Enable debug logging by modifying the logging level in `app.py`:
```python
console_handler.setLevel(logging.DEBUG)
```

## 📝 License

This project is provided as-is for educational and commercial use.

## 🤝 Contributing

Feel free to submit issues, feature requests, or pull requests to improve the API.

## 📞 Support

For issues or questions:
1. Check the logs in the console output
2. Review the error messages in the API responses
3. Verify your OpenAI API configuration

---

**Note**: This API requires an active OpenAI API key and internet connection to function properly. 