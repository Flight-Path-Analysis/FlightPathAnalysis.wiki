# Flight Path Analysis

This project was created as a requirement of the [Erdös Institute](https://www.erdosinstitute.org/)'s Data Science Bootcamp course, under the tutelage of `Teachers and TA's, Fill here`.

The project is not currently complete and is still in the early stages.

For information about licensing or any other external issues please refer to the [README](https://github.com/Andrerg01/FlightPathAnalysis/blob/main/README.md) file present at the repository's root.

With all that out of the way, hi! I'm glad you came to check out our project, please refer to the rest of the wiki if you have any questions, and if you need to contact us, here's the list of developers/maintainers
 - Andre Guimaraes, Lead Developer
   - E-mail: andrerg01@gmail.com
   - GitHub Profile: https://github.com/Andrerg01
   - LinkedIn Page: https://www.linkedin.com/in/dr-andre-r-guimaraes-0002a8142/

## Summary:

This project provides the user with tools to gather and analyze flight and weather data, especially focused on correlating weather information with the flight path of various commercial and non-commercial aircrafts.
The data products produced by this project are as follows:
 - Compressed / Interpolated flight path data
 - Compressed / Interpolated weather data
 - Detailed statistical analysis and plots for both flight data, weather data, and correlational studies
 - Training and testing of machine learning algorithms for predictability of flight patterns given weather conditions as the input, as well as for non-statistical correlational analysis.

To see further results, please refer to our [Results Page] and our [Video Presentation] for the Erdös Institute course presentation.

For guidance on the usage of the tools in the project, please keep reading.

## Features:
 - 

## Usage:

This [Jupyter Notebook](https://github.com/FlightPathAnalysis/FlightPathAnalysis/blob/main/prototyping/prototyping.ipynb) located in the `prototyping` directory in the repository provides a comprehensive usage of all the tools in the program, with example datasets and mock versions of large scale code.

**Note**: For the data gathering portions of code, you'll need access to the OpenSky Database and [Whatever we're using for weather]. This is not required for the rest of the code, and you may use our [Public Sample Dataset](https://drive.google.com/drive/folders/13pp3z1NJYthXFBbyc2x76djZ2SfPZwS8?usp=drive_link) for the rest of the code.
Below is a list of resources to contact the necessary entities to obtain access to the data.
 - OpenSky Contact Page: https://opensky-network.org/about/contact

### Quick Start

1. Clone the repository: `git clone https://github.com/Andrerg01/FlightPathAnalysis.git`
2. Navigate to the directory: `cd FlightPathAnalysis`
3. Install the dependencies: `pip install -r requirements.txt` (Make sure you're in the environment you need)
4. Modify the `config/config.yml` to suit your needs. For questions please consult the [Config File Wiki].
5. (Not yet implemented) Run the main script: `./main.sh` (for Unix) or `main.bat` (for Windows)

## Contributing

We welcome contributions! Please see our [Contribution Guidelines](https://github.com/Andrerg01/FlightPathAnalysis/blob/main/docs/CONTRIBUTING.md) for detailed information on how you can contribute.

## FAQs

The project is brand new and we haven't had many questions yet, but when we do, we'll put the right here ;)

## Acknowledgements
 - Erdös Institute: For hosting the Data Science Bootcamp where this project was conceptualized.
 - OpenSky: For providing access to their comprehensive flight database.