## Persona

### Name: Dr. Emily Thompson

**Age**: 38

**Occupation**: Environmental Scientist and Researcher

**Location**: Guelph, Ontario

**Background**:

Dr. Emily Thompson has a Ph.D. in Environmental Science from the University of Guelph. She has over 4 years of experience studying the impacts of industrial activities on ecosystems. She works at a research institute focusing on water quality and air pollution.

**Goals**:

- Research: Investigate the correlations between industrial emissions and environmental health
- Policy: Provides data-driven insights to aid in creating effective environmental regulations
- Community: Educate the public about current environmental issues and promote sustainable practices

**Challenges**:

- Data Accessibility: Struggles with accessing up-to-date and comprehensive data on emissions and contaminants, especially data that isn't behind a paywall
- Data Integration: Difficult to correlate various data sets on different emission sources

**Motivations**:

- Environmental Preservation: Passionate about protecting natural resources for future generations
- Curiosity: Driven to uncover patterns and solutions to complex and often hidden environmental problems
- Social Responsibility: Committed to improving public health and environmental policies

**How does Emily use our application**:

Emily uses our application to:

- Access Real-Time Data: Uses our free and accurate information on different emission sources
- Analyze Correlations: Identifies patterns between industrial activities and correlation, finding hotspots where actions needs to be taken
- Generates Report: Creates data-supported findings for research papers and policy recommendations
- Collaboration: Shares her findings and visualizations with others, to raise awareness for pressing and overlooked issues

## Visualizations

### Implemented

1. **Average Contaminant Levels**

   A bar chart showing the average amounts of different pollutants and the corresponding regulatory limits for each contaminant. 

   **Why is this visualization important?** 

   This visualization will allow Environmental Scientists like Emily to compare the average concentrations of contaminants against their legally permitted limits. This way, it will make it easier to spot the problems and decide where action is needed. 

   **Data it uses:**
   * **Table:** `contaminant`
   * **Columns:** `contaminant`, `average_minimum`, `average_maximum`, `contaminant_limit`

   **Questions answered:** How do the average amounts of pollutants compare to their legal limits? Are there any pollutants that are too high?

    
2. **Air Emissions Over Time**

   A line chart displaying how often air pollution limits are exceeded over time for specific pollutants.

   **Why is this visualization important?** 

   This visualization will allow scientists and policy regulators to see if there are more or fewer exceedances for each pollutant during different periods. By looking at the chart, they will be able to see if rules and regulations are working and what problems will need attention.

   **Data it uses:**
   * **Table:** `exceedance`
   * **Columns:** `contaminant`, `start_date`, `end_date`, `number_of_exceedances`

   **Question answered:** How has the number of air pollution exceedances changed over time for different pollutants?

### Planned

1. **Industrial Wastewater Quality Comparison**

   A bar chart that will show the levels of pollutants/substances discharged across different industrial facilities.

   **Why is this visualization important?** 

   This visualization will help in understanding how different industries contribute to water pollution. 

   **Data it uses:**
   * **Table:** `industrial_wastewater`
   * **Columns:** `facility`, `parameter_name`, `value`

   **Questions answered:** How do the levels of wastewater pollutants compare among different facilities, and which ones are contributing the most to water pollution?
2. **Stream Water Quality Patterns by Municipality**

   A series of line graphs that will show how the parameters (like pH, dissolved oxygen, etc.) change over time in different municipalities.

   **Why is this visualization important?** 

   This visualization will help us see how the health of the stream varies in different areas. 

   **Data it uses:**
   * **Table:** `water_quality_sample`
   * **Columns:** `station`, `parameter`, `date`, `result`

   **Questions answered:** How have the water quality parameters changed over time in different municipalities? 