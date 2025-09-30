# 🗳️ Lok Sabha Elections 2024 - Data Insights & Visualizations

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/Status-Complete-success.svg" alt="Project Status">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Data_Source-ECI_India-orange.svg" alt="Data Source">
</div>

<div align="center">
  <h3>🏛️ Comprehensive Analysis of India's Largest Democratic Exercise 🏛️</h3>
  <p><em>Extracting insights from 543 constituencies across 28 states and union territories</em></p>
</div>

---

## 📊 Overview

This project presents a comprehensive data science analysis of the **Lok Sabha Elections 2024**, one of the world's largest democratic exercises involving over 900 million eligible voters. Through advanced web scraping, data processing, and interactive visualization techniques, this analysis reveals key electoral patterns, party dynamics, and voting trends across India's diverse political landscape.

### 🎯 Key Achievements
- **Complete Data Pipeline**: From raw web scraping to interactive visualizations
- **543 Constituencies Analyzed**: Comprehensive coverage of all Lok Sabha seats
- **Multi-level Analysis**: National, state, and constituency-level insights
- **Interactive Dashboards**: Dynamic Tableau visualizations for data exploration
- **Professional Web Report**: Modern, responsive presentation of findings

## 🚀 Features

### 🔍 Data Collection
- **Automated Web Scraping**: Using Selenium and BeautifulSoup for ECI website navigation
- **Multi-source Data Extraction**: National seat distribution, state-wise results, and constituency details
- **Robust Error Handling**: Manages dynamic content and navigation challenges

### 📈 Data Processing & Analysis
- **Comprehensive Data Cleaning**: Standardization and validation of electoral data
- **Multi-dimensional Analysis**: Party performance, voting margins, and regional patterns
- **Statistical Insights**: Vote share analysis, margin calculations, and trend identification

### 📊 Visualizations
- **Interactive Maps**: State-wise party dominance and constituency-level results
- **Dynamic Dashboards**: Tableau-powered analytics with drill-down capabilities
- **Comparative Analysis**: Historical trends and cross-party performance metrics


## 🛠️ Technology Stack

### Backend & Data Processing
- **Python 3.8+**: Core programming language
- **Selenium**: Web automation and dynamic content handling
- **BeautifulSoup**: HTML parsing and data extraction
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations

### Visualization & Frontend
- **Tableau**: Interactive dashboard creation
- **HTML5/CSS3**: Modern web presentation
- **JavaScript**: Enhanced user interactions
- **Font Awesome**: Professional iconography

### Data Sources
- **Election Commission of India (ECI)**: Official electoral data
- **Real-time Scraping**: Live data extraction during results announcement

## 📁 Project Structure

```
📦 Lok-Sabha24-Insights/
├── 📂 Runnables/              # Python scripts for data collection and processing
│   ├── 🐍 Initial.py          # National seat distribution scraping
│   ├── 🐍 drop_down.py        # State-wise data extraction with automation
│   ├── 🐍 next_scene.py       # Detailed constituency-level scraping
│   ├── 🐍 merge.py            # Data consolidation and merging
│   ├── 🐍 leading.py          # Leading party identification by state
│   ├── 🐍 State_competition.py # Inter-party competition analysis
│   ├── 🐍 TIE_VIZ.py          # Tie scenario visualization
│   └── 🐍 general_stats.py    # General statistical computations
├── 🌐 index.html              # Main web report (responsive design)
├── 🎨 style.css               # Modern dark theme styling
├── ⚡ script.js               # Interactive functionality
└── 📖 README.md               # Project documentation
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- Chrome/Chromium browser (for Selenium)
- Internet connection for data scraping

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/SnehalKansal/Lok-Sabha-Insights-2024.git
   cd Lok-Sabha-Insights-2024
   ```

2. **Set up virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install selenium beautifulsoup4 pandas numpy requests webdriver-manager
   ```

4. **Download ChromeDriver**
   - The scripts use WebDriver Manager for automatic driver management
   - No manual ChromeDriver installation required

### 🎮 Usage

#### Data Collection Scripts

Run the scripts in the following order for complete data collection:

```bash
# Navigate to Runnables directory
cd Runnables

# 1. Collect national seat distribution
python Initial.py

# 2. Extract state-wise data
python drop_down.py

# 3. Detailed constituency-level scraping (takes longer)
python next_scene.py

# 4. Process and merge data
python merge.py
python leading.py
python State_competition.py
```

#### View the Report

1. **Open the web report**
   ```bash
   # Navigate back to root directory
   cd ..
   
   # Open index.html in your browser
   # On Windows
   start index.html
   
   # On macOS
   open index.html
   
   # On Linux
   xdg-open index.html
   ```

2. **Explore Interactive Features**
   - Navigate using the horizontal menu bar
   - Interact with Tableau visualizations
   - Explore state-wise and constituency-level data

## 📊 Key Insights Discovered

### 🏆 Major Findings
- **BJP Dominance**: 240 seats (44.2%) with majority in 15 states/UTs
- **INC Performance**: 99 seats (18.2%) with strong regional presence
- **Regional Parties**: Significant impact with 204 combined seats
- **Close Contests**: Narrowest margin of just 48 votes in Mumbai North West
- **Landslide Victories**: Largest margin of 1,175,092 votes in Indore

### 📈 Statistical Highlights
- **Total Constituencies**: 543
- **Election Phases**: 7 (April 19 - June 1, 2024)
- **Parties with Single Seats**: 17 parties
- **States with Complete BJP Dominance**: 7 states/UTs
- **BJP-INC Competitive States**: 6 states with close contests

## 🔧 Customization

### Modifying Data Collection
- Update URLs in Python scripts for different election cycles
- Adjust scraping parameters in `Runnables/` scripts
- Modify data processing logic for additional insights

### Customizing Visualizations
- Edit Tableau dashboard configurations
- Update CSS variables in `style.css` for theme changes
- Modify interactive elements in `script.js`

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/AmazingFeature`
3. **Commit changes**: `git commit -m 'Add AmazingFeature'`
4. **Push to branch**: `git push origin feature/AmazingFeature`
5. **Open a Pull Request**

### 🐛 Reporting Issues
- Use GitHub Issues for bug reports
- Include detailed steps to reproduce
- Provide system information and error logs

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Election Commission of India** for providing comprehensive electoral data
- **Tableau Public** for powerful visualization capabilities
- **Python Community** for excellent libraries and tools
- **Open Source Contributors** who make projects like this possible

## 📞 Contact

**Sneha Kansal**
- GitHub: [@SnehaKansal](https://github.com/SnehaKansal)
- Project Link: [Lok Sabha 2024 Insights](https://github.com/SnehaKansal/Lok-Sabha24-Insights)

---

<div align="center">
  <p><strong>Made with ❤️ for Indian Democracy</strong></p>
  <p><em>Empowering citizens through data-driven insights into electoral processes</em></p>
</div>