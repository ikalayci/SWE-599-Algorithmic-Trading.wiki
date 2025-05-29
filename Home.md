  
  
Introduction  
Purpose  
The purpose of this document is to define the requirements for the CyriptoTrader application.
This desktop application aims to simplify, automate, and optimize cryptocurrency trading activities by providing users with real-time coin analysis, trading signal generation, and (optionally) trade execution functionalities using the Binance exchange API.  
The tool is primarily designed for:  
Retail traders seeking data-driven trade signals.  
Amateur and professional algorithmic traders who want a GUI-based platform.  
Technical analysts interested in monitoring multiple cryptocurrencies at once.  
The bot emphasizes multi-coin monitoring, multithreaded analysis, technical analysis strategy blending, and risk management automation (via stop-loss and take-profit features), offering a balance between control and automation.  
Scope  
The CyriptoTrader application allows users to:  
Connect securely to the Binance platform through API credentials.  
Select multiple cryptocurrencies for simultaneous monitoring.  
Perform technical analysis using widely accepted indicators such as Simple Moving Average (SMA), Relative Strength Index (RSI), Moving Average Convergence Divergence (MACD), and Bollinger Bands.  
Generate trading signals (BUY, SELL, HOLD) based on individual indicator outputs and configurable weightings.  
Simulate buy and sell orders with balance tracking, or optionally place live trades (extensions planned).  
Visualize market trends with dynamic graphical charts and live updating signal tables.  
Configure trading parameters, coin lists, and strategies through an intuitive graphical settings panel.  
Maintain a historical transaction log and activity logs for monitoring past actions.  
The application currently operates in simulation mode by default, avoiding live trades unless specifically modified. However, the design ensures future scalability for integration of live trading modes or expansion to other exchanges. The code is stored at .  
Objectives  
The primary objectives of CyriptoTrader are:  
To automate the tedious monitoring and analysis of multiple coins.  
To increase consistency and reduce emotion-driven trading decisions.  
To offer a simple yet powerful interface for users who may not be proficient in programming.  
To maintain a system that is easily customizable, extensible, and transparent to users (e.g., users can tune strategy parameters or view detailed logs).  
Target Audience  
This document and the system it describes are intended for:  
Software developers maintaining or extending the application.  
End-users (individual cryptocurrency traders) seeking a personal assistant for trading.  
Technical stakeholders considering integration into larger trading systems.  
QA teams testing functionalities against documented requirements.  
Future project contributors or collaborators.  
Definitions, Acronyms, and Abbreviations  
Functional Requirements  
 User Interface Requirements  
FR1. Main Application Window  
FR1.1: The application must provide a main window with minimum dimensions of 1200x800 pixels  
FR1.2: The window must display the application name and version  
FR1.3: The interface must be organized using a tab-based layout  
FR2. Settings Management  
FR2.1: Provide input fields for Binance API credentials:  
API Key  
API Secret  
FR2.2: Allow configuration of trading parameters:  
Timeframe selection (default: 15m)  
Stop-loss percentage (default: 3.0%)  
Take-profit percentage (default: 2.0%)  
Maximum USDT per trade (default: 10.0)  
Maximum concurrent positions (default: 5)  
Minimum signal score (default: 75)  
FR2.3: Support saving and loading of user settings  
FR2.4: Provide ability to exclude specific cryptocurrencies from trading  
FR3. Trading Interface  
FR3.1: Display active trades in a table format showing:  
Cryptocurrency pair  
Entry price  
Current price  
Profit/Loss  
Position size  
FR3.2: Provide Start/Stop trading controls  
FR3.3: Display real-time account balance  
FR3.4: Show current profit/loss statistics  
FR4. Trade History  
FR4.1: Maintain a log of all executed trades  
FR4.2: Display historical trades with details:  
Entry/Exit prices  
Profit/Loss  
Trade duration  
Reason for closure  
FR5. Market Analysis  
FR5.1: Provide real-time market scanning  
FR5.2: Display technical analysis results  
FR5.3: Show trading signals and scores  
FR5.4: Allow enabling/disabling of live analysis updates  
 Trading Engine Requirements  
FR6. Market Operations  
FR6.1: Connect to Binance API using user credentials  
FR6.2: Fetch market data for supported trading pairs  
FR6.3: Perform technical analysis using multiple indicators  
FR6.4: Generate trading signals based on analysis  
FR7. Trade Execution  
FR7.1: Execute market buy orders when valid signals are detected  
FR7.2: Manage position sizes based on user settings  
FR7.3: Implement stop-loss and take-profit orders  
FR7.4: Support manual position closing  
FR8. Position Management  
FR8.1: Track all open positions  
FR8.2: Monitor position profit/loss  
FR8.3: Automatically close positions based on stop-loss/take-profit  
FR8.4: Update position status in real-time  
 Data Management Requirements  
FR9. Configuration Storage  
FR9.1: Store user settings persistently  
FR9.2: Secure storage of API credentials  
FR9.3: Maintain excluded coins list  
  
FR10. Logging  
FR10.1: Log all trading activities  
FR10.2: Log system events and errors  
FR10.3: Display logs in the UI  
FR10.4: Save logs to files  
Non-Functional Requirements  
Performance Requirements  
NFR1. Response Time  
NFR1.1: UI updates must occur within 1 second  
NFR1.2: Market data fetching must not exceed 2 seconds  
NFR1.3: Trade execution must complete within 3 seconds  
NFR2. Reliability  
NFR2.1: The system must handle network interruptions gracefully  
NFR2.2: Automatic recovery from API connection losses  
NFR2.3: No data loss during unexpected shutdowns  
 Security Requirements  
NFR3. Data Protection  
NFR3.1: Secure storage of API credentials  
NFR3.2: Encrypted configuration files  
NFR3.3: Secure communication with Binance API  
 Usability Requirements  
NFR4. User Interface  
NFR4.1: Intuitive navigation between functions  
NFR4.2: Clear presentation of trading information  
NFR4.3: Responsive controls and feedback  
NFR5. Internationalization  
NFR5.1: Support for multiple languages  
NFR5.2: Easy language switching  
NFR5.3: Consistent translations across the application  
 Technical Requirements  
NFR6. Platform Compatibility  
NFR6.1: Windows 10/11 support  
NFR6.2: Minimum screen resolution of 1200x800  
NFR6.3: Python 3.x compatibility  
NFR7. Resource Usage  
NFR7.1: Maximum memory usage of 500MB  
NFR7.2: CPU usage below 25% during normal operation  
NFR7.3: Efficient network bandwidth usage  
System Constraints  
Must use Binance public API  
Requires active internet connection  
Limited to spot trading only  
Trading pairs limited to USDT markets  
Technical analysis restricted to available indicators  
Dependencies  
PyQt6 for GUI  
CCXT for exchange integration  
TA library for technical analysis  
Python 3.x runtime environment  
Active Binance account with API access  
Diagrams  
Use Case Diagram  
  
Architecture Diagram  
  
UML Diagram  
  
 State Diagram  
  
Sequence Diagram  
  
User Interface  
  
  
  
Functions in Pseudo Code  
 Main Application Functions  
FUNCTION main():  
 Initialize QApplication  
 Create MainWindow instance  
 Show window  
 Execute application loop  
 Trading Engine  
CLASS TradingEngine:  
 FUNCTION \_\_init\_\_(config):  
 Initialize trading parameters  
 Set up exchange connection  
 Initialize trade tracking  
  
 FUNCTION start():  
 Connect to exchange  
 Start trading thread  
 Begin market monitoring  
  
 FUNCTION stop():  
 Stop trading operations  
 Close exchange connection  
 Clean up resources  
  
 FUNCTION \_trading\_loop():  
 WHILE trading is active:  
 IF stopping:  
 Check positions  
 Continue  
 Scan markets for opportunities  
 Execute valid trades  
 Monitor active positions  
 Sleep for interval  
  
 FUNCTION \_analyze\_market(data):  
 Calculate RSI  
 Calculate MACD  
 Calculate Bollinger Bands  
 Calculate Volume metrics  
 Return analysis score and indicators  
  
 FUNCTION \_check\_positions():  
 FOR each active position:  
 Check current price  
 Verify stop loss  
 Verify take profit  
 Execute closing if conditions met  
 Market Analysis  
CLASS MarketAnalyzer:  
 FUNCTION \_\_init\_\_():  
 Set analysis parameters  
 Initialize indicators  
  
 FUNCTION analyze\_market(data):  
 Calculate technical indicators  
 Compute market score  
 Generate trading signals  
 Return analysis results  
  
 FUNCTION \_calculate\_score(indicators):  
 Start with base score  
 Adjust for RSI  
 Adjust for MACD  
 Adjust for volume  
 Adjust for trend  
 Return final score  
  
 FUNCTION \_generate\_signals(score):  
 IF score >= 80: RETURN "STRONG BUY"  
 IF score >= 65: RETURN "BUY"  
 IF score <= 35: RETURN "SELL"  
 RETURN "NEUTRAL"  
 Configuration Management  
CLASS ConfigManager:  
 FUNCTION \_\_init\_\_():  
 Set up configuration paths  
 Load default settings  
 Initialize configuration  
  
 FUNCTION load\_config():  
 Read configuration file  
 Merge with defaults  
 Return configuration  
  
 FUNCTION save\_config(config\_data):  
 Validate configuration  
 Write to configuration file  
 Update current settings  
  
 FUNCTION validate\_trading\_config():  
 Check required fields  
 Validate numerical values  
 Verify trading rules  
 Return validation status  
 Cache Management  
CLASS CacheBase:  
 FUNCTION \_\_init\_\_(max\_size, expiry\_seconds):  
 Initialize cache parameters  
 Set up storage  
  
 FUNCTION get(key):  
 Check cache for key  
 Verify expiration  
 Return value if valid  
  
 FUNCTION set(key, value):  
 Clean old entries if needed  
 Store new value with timestamp  
  
CLASS OHLCVCache(CacheBase):  
 FUNCTION get\_for\_timeframe(symbol, timeframe):  
 Return cached OHLCV data  
  
 FUNCTION set\_for\_timeframe(symbol, timeframe, data):  
 Cache OHLCV data  
 Language Management  
CLASS LanguageManager:  
 FUNCTION \_\_init\_\_():  
 Initialize supported languages  
 Load translations  
 Set default language  
  
 FUNCTION \_\_(key):  
 Return translation for key  
  
 FUNCTION set\_language(lang\_code):  
 Change current language  
 Save preference  
 Return success status  
 Logging System  
CLASS Logger:  
 FUNCTION \_\_init\_\_(log\_dir):  
 Set up logging directory  
 Initialize log files  
  
 FUNCTION log(message, level):  
 Format log message  
 Write to log file  
 Return formatted message  
  
 FUNCTION cleanup\_old\_logs(days):  
 Remove logs older than specified days  
 Return cleanup status  
 UI Components  
CLASS OptimizedTableWidget:  
 FUNCTION \_\_init\_\_():  
 Initialize table properties  
 Set up visual styling  
  
 FUNCTION setup\_table():  
 Configure table behavior  
 Set up headers  
 Apply styling  
 Statistics Tracking  
CLASS TradingStats:  
 FUNCTION \_\_init\_\_():  
 Initialize trading metrics  
 Set up history tracking  
  
 FUNCTION add\_trade\_history(trade\_data):  
 Update trade history  
 Calculate new statistics  
 Update performance metrics  
  
  
How Market Analysis and Trading Operations are Managed  
The analysis process begins in the MarketAnalyzer class, which implements a sophisticated scoring system for cryptocurrency trading opportunities. The system employs multiple technical indicators to evaluate market conditions and generate trading signals. The primary analysis starts with the calculation of the Relative Strength Index (RSI) with a 14-period window. This momentum indicator helps identify overbought or oversold conditions in the market. The analysis also incorporates the Moving Average Convergence Divergence (MACD) indicator, using standard parameters of 12 periods for the fast line, 26 periods for the slow line, and a 9-period signal line.  
The analysis process then extends to volume analysis, where the system calculates a 20-period volume moving average and compares current volume to this average to identify significant market activity. Bollinger Bands are also utilized to understand price volatility and potential reversal points. The system calculates the position of the current price within the Bollinger Bands to gauge market extremes.  
The scoring system starts with a base score of 50 and adjusts it based on various technical indicators. RSI contributes significantly to the score, adding 20 points for oversold conditions (RSI < 30) and subtracting 20 points for overbought conditions (RSI > 70). MACD crossovers influence the score by adding or subtracting 15 points depending on whether the MACD line is above or below the signal line. Volume analysis can add up to 10 points when the volume ratio exceeds 1.5 times the average, indicating strong market interest.  
Trading operations are managed by the TradingEngine class, which operates on a separate thread to ensure responsive market monitoring. The engine begins by establishing a connection to the Binance exchange using the CCXT library, which provides a unified interface for cryptocurrency trading. The trading loop continuously monitors market conditions and manages active positions.  
When scanning for trading opportunities, the engine first checks if the maximum number of allowed positions hasn't been reached. It then applies the analysis results to identify potential trades. A trade is executed only if the analysis score exceeds the minimum threshold (typically 75) and other conditions such as minimum volume requirements are met. The engine implements risk management through stop-loss and take-profit orders. Stop-loss is set at 3% below the entry price by default, while take-profit targets are set at 2% above the entry price.  
Position management is handled through continuous monitoring of open positions. The engine regularly checks current prices against stop-loss and take-profit levels. When these levels are breached, the engine automatically creates market orders to close the positions. The system also maintains detailed statistics of trading performance, including total trades, winning percentage, and average profit per trade.  
The entire trading process is supported by a caching system that optimizes data retrieval and reduces API calls. The OHLCVCache class specifically handles caching of price and volume data for different timeframes, while the IndicatorCache manages technical indicator calculations. This caching mechanism helps in maintaining trading system performance while staying within exchange API rate limits.  
All trading activities are logged through a comprehensive logging system that records both successful and failed trades, along with relevant market conditions and analysis scores at the time of execution. This logging system is crucial for post-trade analysis and system optimization. The trading engine also implements safety measures such as graceful shutdown procedures that ensure all positions are properly closed when the system is stopped.  
The system's modular design allows for easy modification of trading parameters and strategies through a configuration management system. Trading rules, including maximum position size, allowed trading pairs, and risk management parameters, can be adjusted without modifying the core trading logic. This flexibility makes it possible to adapt the trading strategy to changing market conditions or risk preferences.  
Lessons Learnt  
Throughout the development of the CyriptoTrader project, several key lessons emerged. First, integrating real-time APIs like Binance's required careful handling of asynchronous events, error management, and rate limiting to ensure stable and reliable operations. Second, designing a multithreaded application emphasized the importance of thread safety and performance optimization, particularly when processing large volumes of market data. Third, developing a scoring system for trading decisions highlighted the need to balance complexity and clarity, simpler rules often provided more interpretable results, while complex combinations increased risk of overfitting. Lastly, building a user-friendly graphical interface using PyQt reinforced the value of intuitive UX design in reducing user errors and improving system adoption. These lessons will be valuable for future projects involving financial systems, real-time data processing, and user-centered application design.  
 Challenges  
The development of CyriptoTrader presented several key challenges. Managing real-time data from the Binance API required careful threading and caching to maintain UI responsiveness. Designing a reliable scoring system for multiple technical indicators involved extensive tuning to ensure signal consistency and avoid overfitting.  
Handling API errors and ensuring graceful recovery from network interruptions added complexity to the system’s stability. Additionally, implementing a responsive GUI with live updates using PyQt6 demanded performance-conscious design. Lastly, the absence of historical back testing limited the ability to fully validate the strategy under diverse market conditions. These challenges shaped the final architecture and highlighted the need for robust design and risk controls.  
Conclusion  
The development of the CyriptoTrader provided an insightful experience into the world of algorithmic trading, real-time data analysis, and automated decision-making. By integrating technical indicators such as RSI, MACD, and Bollinger Bands, the system successfully analyzes multiple cryptocurrencies in parallel and produces actionable trading signals. The bot is designed with flexibility, modularity, and future scalability in mind, enabling both novice and experienced traders to benefit from automated market monitoring. While the current version emphasizes simulation-based testing to avoid financial risk, the architecture supports seamless expansion to live trading. This project not only demonstrated the practical application of software engineering principles but also highlighted the complexities of trading automation, underlining the importance of risk control and performance optimization in financial software development.