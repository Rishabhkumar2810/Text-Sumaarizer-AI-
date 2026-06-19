# Text Summarizer

A professional AI-powered text summarization application built with FastAPI and Hugging Face Transformers. Instantly convert lengthy content into concise, intelligent summaries using advanced deep learning models.

## Features

- **Fast Processing**: Generate summaries in 2-5 seconds
- **AI-Powered**: Uses fine-tuned T5 model trained on the SAMSum dataset
- **Web Interface**: Clean, responsive UI built with modern CSS and vanilla JavaScript
- **REST API**: FastAPI backend for easy integration
- **Local Processing**: All processing happens locally - no external API calls
- **Multiple Input Formats**: Support for text input, file uploads (.txt, .md, .csv)
- **Adjustable Settings**: Configure summary length and output style

## Technology Stack

- **Backend**: FastAPI, Uvicorn
- **AI Model**: Hugging Face Transformers (T5)
- **Training**: PyTorch, transformers library
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Dataset**: SAMSum dataset (16k+ dialogue summaries)

## Requirements

- Python 3.8+
- PyTorch
- Transformers (Hugging Face)
- FastAPI
- Uvicorn
- CUDA (optional, for GPU acceleration)

## Installation

1. **Clone or extract the project**
   ```bash
   cd text_summarizer
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install fastapi uvicorn torch transformers
   ```

   Or install all requirements:
   ```bash
   pip install -r requirements.txt
   ```

4. **Verify the saved model exists**
   The model should be in the `saved_summary_model/` directory. If not, refer to the training section.

## Usage

### Start the Server

```bash
python app.py
```

Or use uvicorn directly:
```bash
python -m uvicorn app:app --reload --host 0.0.0.0 --port 5000
```

The application will start at `http://localhost:5000`

### Web Interface

1. Open `http://localhost:5000` in your browser
2. Paste or upload your text
3. Click **Summarize** to generate a summary
4. Copy or download the result

### API Usage

#### POST /summarize

Generate a summary from text.

**Request:**
```json
{
  "dialogue": "Your text content here...",
  "length": "medium",
  "style": "informative"
}
```

**Parameters:**
- `dialogue` (string, required): The text to summarize
- `length` (string, optional): "short", "medium", or "long" (default: "medium")
- `style` (string, optional): "informative", "conversational", or "bulletpoints" (default: "informative")

**Response:**
```json
{
  "summary": "Generated summary text..."
}
```

**Example with cURL:**
```bash
curl -X POST http://localhost:5000/summarize \
  -H "Content-Type: application/json" \
  -d '{
    "dialogue": "Your text here...",
    "length": "medium",
    "style": "informative"
  }'
```

## Project Structure

```
text_summarizer/
├── app.py                          # FastAPI application
├── index.html                      # Web interface
├── readme.md                       # This file
├── text_summarizer.ipynb          # Training notebook
├── saved_summary_model/           # Fine-tuned T5 model
│   ├── config.json
│   ├── generation_config.json
│   ├── model.safetensors
│   ├── tokenizer.json
│   └── tokenizer_config.json
├── samsum-train.csv               # Training dataset
├── samsum-validation.csv          # Validation dataset
├── samsum-test.csv                # Test dataset
├── results/                       # Training results and checkpoints
└── anaconda_projects/             # Environment configuration
```

## Model Details

### Architecture
- **Base Model**: T5-Small (60M parameters)
- **Task**: Abstractive Summarization
- **Training Data**: SAMSum dataset (16k conversations + summaries)
- **Input Length**: 512 tokens (max)
- **Output Length**: 60-180 tokens (configurable)

### Training Configuration
- **Epochs**: 6
- **Batch Size**: 8
- **Learning Rate**: Default (5e-5)
- **Warmup Steps**: 500
- **Optimizer**: AdamW
- **Loss**: Cross-entropy

## API Endpoints

### GET /
Returns the web interface (index.html)

### POST /summarize
Generates a summary from input text
- **Content-Type**: application/json
- **Status Code**: 200 on success, 400 on error

## Environment Variables (Optional)

```bash
# Set port (default 5000)
PORT=5000

# Enable debug mode
DEBUG=true

# Set device (cpu, cuda, mps)
DEVICE=cuda
```

## Performance Tips

1. **GPU Acceleration**: Install CUDA and ensure PyTorch can access GPU
   ```bash
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
   ```

2. **First Run**: Model loading may take 10-15 seconds on first request
3. **Batch Processing**: For production, consider adding batch processing capabilities
4. **Caching**: Implement response caching for identical inputs

## Troubleshooting

### Model not found error
- Ensure `saved_summary_model/` directory exists with all required files
- Run the training notebook if model files are missing

### Port already in use
```bash
python -m uvicorn app:app --reload --port 5001
```

### Out of memory error
- Reduce batch size in app.py
- Use CPU instead of GPU (slower but uses less memory)
- Reduce max_length parameter in summarize endpoint

### Slow processing
- Check if GPU is being used: Enable CUDA in PyTorch
- Monitor system resources
- Consider using a smaller model variant

## Training Your Own Model

Refer to `text_summarizer.ipynb` for:
- Data preprocessing
- Model training with custom datasets
- Fine-tuning hyperparameters
- Evaluation metrics

### Quick Training Start
```bash
jupyter notebook text_summarizer.ipynb
```

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues, questions, or suggestions, please open an issue or contact the development team.

## Changelog

### Version 1.0.0
- Initial release
- FastAPI backend
- Web UI with professional design
- T5 model integration
- SAMSum dataset training
- API endpoints for summarization

## References

- [Hugging Face Transformers](https://huggingface.co/transformers/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [T5 Model Paper](https://arxiv.org/abs/1910.10683)
- [SAMSum Dataset](https://huggingface.co/datasets/samsum)

---

**Built with ❤️ for efficient content summarization**
