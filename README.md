# 📊 Financial Sentiment Analysis

A comprehensive web application for analyzing sentiment in financial texts, news articles, and market commentary using client-side JavaScript. No backend or API key required!

## Features

✨ **Core Features:**
- 🔍 **Real-time Sentiment Analysis** - Analyze financial text instantly with positive/negative/neutral classification
- 📈 **Sentiment Score Visualization** - Interactive doughnut chart showing sentiment breakdown
- 🏷️ **Keyword Extraction** - Automatically identifies and categorizes financial keywords
- 📊 **Analysis History** - Tracks and visualizes sentiment analysis history with bar charts
- 📋 **Detailed Metrics** - Shows word count, financial terms count, text length, and analysis time
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Fast & Lightweight** - Client-side processing means instant results without server delays

## How It Works

### Sentiment Analysis Algorithm
The application uses a comprehensive financial keyword dictionary approach:

1. **Text Processing**: Extracts and normalizes words from input text
2. **Keyword Matching**: Compares words against curated financial keyword dictionaries
3. **Sentiment Scoring**: Calculates sentiment based on positive/negative/neutral word occurrences
4. **Confidence Calculation**: Determines confidence based on keyword density
5. **Visualization**: Displays results with charts and detailed breakdowns

### Keyword Categories

**Positive Keywords** (~60 terms):
- Growth-related: growth, gains, surge, rally, bullish, uptrend
- Performance: outperform, beat, record, momentum, breakout
- Quality: strong, excellent, outstanding, robust, solid
- Actions: expand, accelerate, improve, recover, thrive

**Negative Keywords** (~60 terms):
- Decline-related: loss, decline, crash, collapse, downtrend
- Performance: miss, underperform, weak, poor, slump
- Risk: risk, warning, concern, uncertainty, volatility
- Issues: bankruptcy, recession, crisis, troubled, failed

**Neutral Keywords** (~50 terms):
- Market terms: stock, trading, exchange, investment, sector
- Financial metrics: price, volume, margin, ratio, yield
- Operations: merger, acquisition, dividend, valuation

## File Structure

```
Financial Sentiment Analysis/
├── index.html      # Main HTML structure with sections for input and results
├── styles.css      # Responsive styling with gradient themes
├── script.js       # JavaScript sentiment analysis engine
└── README.md       # This documentation
```

## How to Use

### Basic Usage

1. **Open the Application**
   - Simply open `index.html` in any modern web browser
   - No installation or dependencies required

2. **Enter Financial Text**
   - Paste financial news, earnings calls, market analysis, or any text
   - Example: "Apple beats earnings expectations with strong revenue growth"

3. **Analyze Sentiment**
   - Click the "Analyze Sentiment" button
   - Or press Ctrl+Enter for quick analysis

4. **Review Results**
   - View sentiment classification (Positive/Negative/Neutral)
   - Check confidence score and sentiment breakdown
   - Review detected keywords in each category
   - Track analysis history with visualization

### Keyboard Shortcuts
- `Ctrl+Enter` - Analyze the text
- `Clear` button - Reset the input and results

## Results Breakdown

### Sentiment Labels
- **POSITIVE** (Score > 0.15): Bullish indicators, growth signals, positive outlook
- **NEGATIVE** (Score < -0.15): Bearish indicators, risk factors, decline signals
- **NEUTRAL** (Score between -0.15 and 0.15): Balanced or mixed sentiment

### Metrics Explained
- **Sentiment Score**: Range from -1 to +1 (negative to positive)
- **Confidence**: Percentage based on keyword density and financial term count
- **Sentiment Breakdown**: Percentage distribution of positive/negative/neutral words
- **Financial Terms**: Count of detected financial keywords
- **Word Count**: Total words in analyzed text
- **Analysis Time**: Processing time in milliseconds

## Advanced Features

### Analysis History
- Automatically tracks all analyses in the current session
- Visual bar chart showing sentiment trends over time
- Compare sentiment across multiple analyses

### Keyword Detection
- Automatic extraction of relevant financial keywords
- Color-coded by sentiment (green for positive, red for negative, gray for neutral)
- Hover effects for better interactivity

### Visual Analytics
- **Doughnut Chart**: Shows sentiment composition
- **Bar Chart**: Displays analysis history trends
- **Responsive Grid**: Details displayed in organized layout

## Browser Compatibility

✅ **Supported Browsers:**
- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Any modern browser supporting:
  - ES6 JavaScript
  - CSS Grid & Flexbox
  - HTML5 Canvas (for charts)

## Technical Details

### Dependencies
- **Chart.js** (v3.x) - For chart visualizations (loaded from CDN)
- No other external dependencies - pure vanilla JavaScript!

### Performance
- Text analysis typically completes in < 10ms
- Optimized for texts up to 10,000+ words
- Memory-efficient keyword matching using Set data structures

### Data Privacy
- ✅ **100% Client-Side Processing** - Your data never leaves your browser
- No API calls or backend submissions
- Completely private and secure analysis

## Customization

### Adding More Keywords

To add custom keywords, edit the `initializeDictionaries()` method in `script.js`:

```javascript
this.positiveKeywords = new Set([
    'existing', 'keywords', 'your', 'custom', 'words'
]);
```

### Adjusting Sentiment Thresholds

Modify sentiment score thresholds in the `analyzeText()` method:
```javascript
if (sentimentScore > 0.15) {  // Change 0.15 for different threshold
    sentimentLabel = 'POSITIVE';
}
```

### Styling Customization

Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --success-color: #10b981;
    --danger-color: #ef4444;
    /* ...other variables */
}
```

## Use Cases

📈 **Investor Analysis**
- Analyze financial news sentiment before trading decisions
- Monitor market commentary and analyst reports
- Track sentiment trends over time

📰 **News Analysis**
- Quickly assess news articles for sentiment
- Compare sentiment across multiple sources
- Identify bias in financial reporting

🔍 **Due Diligence**
- Evaluate company announcements
- Analyze earnings call transcripts
- Review investor presentations

💼 **Market Research**
- Analyze social media financial discussions
- Monitor sector-specific sentiment
- Track market sentiment changes

## Limitations

⚠️ **Known Limitations:**
- Dictionary-based approach (no AI/ML models)
- May not catch sarcasm or context-dependent sentiment
- Requires financial terms to be present for analysis
- Performance may vary with extremely long texts (10,000+ words)

## Future Enhancements

🚀 **Planned Features:**
- Machine learning sentiment model for better accuracy
- Support for multiple languages
- Export analysis reports (PDF/CSV)
- Integration with financial APIs for real-time data
- Sentiment trend predictions
- Customizable keyword dictionaries
- Dark mode theme

## Troubleshooting

### Chart Not Displaying
- Ensure Chart.js is loaded (check browser console)
- Try refreshing the page
- Clear browser cache

### Sentiment Not Analyzing
- Check that text is entered in the textarea
- Ensure your text contains English words
- Try with a sample financial text

### Performance Issues
- Reduce text length if analyzing very large documents
- Try using a different browser
- Close other browser tabs

## License

This project is open-source and free to use. Modify and distribute as needed.

## Support

For issues or suggestions, check the browser console for error messages and ensure:
1. Browser supports ES6 JavaScript and CSS Grid
2. Chart.js CDN is accessible
3. JavaScript is enabled in your browser

---

**Version:** 1.0  
**Last Updated:** April 2026  
**Created with:** HTML5, CSS3, Vanilla JavaScript
