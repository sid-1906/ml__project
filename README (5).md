# ML Project for Netlify Deployment

This repository contains ML project files for Netlify deployment.

## Manual Netlify Deployment

To deploy this to Netlify:

1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag and drop the files from this repository 
3. No build step required

Or deploy directly from GitHub:

1. Go to [Netlify](https://app.netlify.com/start)
2. Click "Import from Git"
3. Select GitHub and this repository: `Parthsawant1298/yolo-project-1741279567`
4. **Important!** In the build settings:
   - Clear the build command (leave it empty)
   - Set the publish directory to `/`
   - Click "Show advanced" and disable asset optimization

## Running Locally

1. Clone this repository:
   ```
   git clone https://github.com/Parthsawant1298/yolo-project-1741279567
   cd yolo-project-1741279567
   ```

2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Run the model:
   ```
   python load_model.py
   ```

## Project Structure

- `load_model.py`: ML model loading and inference code
- `best_model.pt`: Trained machine learning model
- `requirements.txt`: Required Python packages
