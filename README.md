# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE:08/12/2026                                                                         
### REGISTER NUMBER : 212225230147
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 
using a suitable rubric.

## Procedure

### 1. Define the Scenario and Use Case

**Scenario:**

The agricultural industry faces several challenges, including water scarcity, unpredictable weather conditions, crop diseases, and inefficient farming methods. Traditional farming requires farmers to manually monitor soil conditions and irrigation requirements.

An AI-powered smart agriculture system can address these problems by using IoT sensors and AI technologies to monitor agricultural fields, analyse environmental conditions, and automate irrigation.

**Target Audience:**

Farmers, agricultural researchers, agritech companies, and agricultural management organizations.

**Main Objectives:**

- Monitor soil moisture, temperature, and humidity in real time.
- Automate irrigation based on soil moisture levels.
- Detect early signs of crop diseases.
- Reduce water wastage through intelligent irrigation.
- Improve crop productivity and farming efficiency.
- Provide useful recommendations based on collected agricultural data.

### 2. Identify Prompt Patterns for Each Design Aspect

## 1. Zero-shot Prompting

**Definition:**

Zero-shot prompting is a technique where an AI model is given a task without providing any examples. The model generates an answer based on its existing knowledge and understanding.

**Prompt:**

"Design an AI-powered smart agriculture system that uses IoT sensors to monitor soil moisture, temperature, and humidity. Explain how the system can automatically control irrigation, reduce water wastage, and improve crop productivity. Present the explanation in simple language."

**Generated Output:**

An AI-powered smart agriculture system uses IoT sensors and artificial intelligence to monitor agricultural conditions and automate farming activities.

**Working Process:**

1. Data Collection: Soil moisture, temperature, and humidity sensors collect information from the agricultural field.
2. Data Processing: A microcontroller receives sensor readings and sends the information to an AI-based monitoring system.
3. Data Analysis: The AI system analyses the collected data and identifies whether the soil requires water.
4. Automatic Irrigation: If soil moisture is below the required level, the system activates the water pump.
5. Monitoring: Farmers can monitor field conditions through a mobile application.

**Benefits:**

- Reduces unnecessary water consumption.
- Saves time and manual effort.
- Improves irrigation efficiency.
- Helps maintain suitable soil conditions.
- Supports better crop productivity.

Thus, smart agriculture helps farmers make better decisions using real-time data and automation.

**Evaluation:**

The model generated a relevant and complete explanation without examples, and the output followed the requested simple-language format.

## 2. Few-shot Prompting

**Definition:**

Few-shot prompting provides a small number of examples before asking the AI model to perform a similar task. The examples help the model understand the expected response format and pattern.

**Prompt:**

"You are an AI assistant for smart agriculture. Study the examples and generate a suitable recommendation.

Example 1:

Soil Moisture: 20%

Temperature: 35°C

Condition: Soil is dry.

Recommendation: Start irrigation to provide sufficient water to crops.

Example 2:

Soil Moisture: 75%

Temperature: 28°C

Condition: Soil has sufficient moisture.

Recommendation: Stop irrigation to avoid unnecessary water usage.

Example 3:

Soil Moisture: 45%

Temperature: 30°C

Condition: Soil has moderate moisture.

Recommendation: Monitor soil moisture and schedule irrigation if it decreases.

Now analyse:

Soil Moisture: 15%

Temperature: 38°C

Generate the condition and recommendation using the same format."

**Generated Output:**

Soil Moisture: 15%

Temperature: 38°C

Condition: Soil is extremely dry, and the high temperature may increase water loss through evaporation.

Recommendation: Start irrigation to provide sufficient water to the crops. Continue monitoring soil moisture and stop the pump when the required moisture level is reached.

**Expected Result:**

The irrigation system provides water when needed and helps prevent unnecessary water consumption.

**Evaluation:**

The AI followed the examples’ format and produced an appropriate recommendation for the new soil condition.

## 3. Chain of Thought Prompting

**Definition:**

Chain of Thought prompting encourages an AI model to break a complex problem into smaller logical steps before providing a final answer. It helps organize problem-solving and produce structured explanations.

**Prompt:**

"A smart agriculture system detects that soil moisture has decreased from 60% to 18% within a short period, while the temperature has increased to 37°C. Analyse this situation by considering the soil condition, possible reasons for moisture reduction, irrigation requirements, and suitable actions. Present the important steps clearly and provide a final recommendation."

**Generated Output:**

**Step 1: Identify the Soil Condition**

The soil moisture has decreased from 60% to 18%, indicating that the soil is becoming dry and may not contain sufficient water for healthy crop growth.

**Step 2: Identify Possible Reasons**

- High temperature can increase evaporation.
- Plants may absorb more water during hot weather.
- Insufficient irrigation can reduce soil moisture.

**Step 3: Analyse Irrigation Requirements**

The system should check crop-specific moisture requirements before deciding the amount of irrigation needed.

**Step 4: Take Suitable Action**

- Activate irrigation if moisture is below the required threshold.
- Monitor soil moisture continuously.
- Stop irrigation when the target moisture level is reached.

**Final Recommendation:**

Initiate controlled irrigation based on the crop’s moisture requirements and continue monitoring to prevent water wastage.

**Evaluation:**

The output organized the situation into clear steps, considered possible causes, and provided a suitable final recommendation.

## 4. Persona Pattern

**Definition:**

Persona Pattern prompting assigns a specific role or identity to an AI model. This helps generate responses from the perspective of a particular professional or expert.

**Prompt:**

"Act as an experienced agricultural technology specialist with knowledge of IoT and artificial intelligence. Explain how you would design a smart irrigation system for a farm using soil moisture sensors, temperature sensors, a microcontroller, and an automatic water pump. Recommend suitable technologies and explain how the system helps farmers save water and improve crop growth."

**Generated Output:**

As an agricultural technology specialist, I recommend an IoT-based smart irrigation system that continuously monitors soil conditions and automatically controls water supply.

**Recommended Components:**

| Component | Purpose |
|---|---|
| Soil Moisture Sensor | Measures water content in soil. |
| Temperature Sensor | Monitors environmental temperature. |
| ESP32 Microcontroller | Collects sensor data and controls the system. |
| Relay Module | Controls the water pump. |
| Water Pump | Supplies water to agricultural fields. |
| Mobile Application | Displays sensor readings and notifications. |

**Working Process:**

Sensors collect soil moisture and temperature information. ESP32 processes the readings and checks whether moisture is below the required threshold. If the soil is dry, the relay activates the pump. When sufficient moisture is reached, the pump is switched OFF. Farmers receive updates through a mobile application.

**Recommended Technologies:**

- Hardware: ESP32, soil moisture sensor, temperature sensor, relay module.
- Programming: Embedded C or Arduino IDE.
- Communication: Wi-Fi and MQTT.
- Dashboard: Blynk or a web-based monitoring application.
- Data Analysis: Python and machine learning.

**Expected Benefits:**

- Reduces manual irrigation work.
- Saves water and electricity.
- Provides real-time field monitoring.
- Improves irrigation management.
- Supports efficient farming.

**Evaluation:**

The model adopted the specialist role and provided organized, practical component and technology recommendations.

## 5. Reverse Prompting

**Definition:**

Reverse prompting is a technique in which an AI model analyses a desired output or solution and works backwards to identify the prompt, requirements, or steps needed to produce it.

**Prompt:**

"The desired output is an AI-powered smart irrigation system that automatically waters crops when soil moisture becomes too low, stops irrigation when sufficient moisture is reached, and sends alerts to farmers through a mobile application.

Work backwards from this expected result and generate a detailed prompt that could be given to an AI system to design this solution. Include hardware components, software technologies, working process, and expected results."

**Generated Output:**

**Reverse-Generated Prompt:**

"Design an IoT-based smart irrigation system using an ESP32 microcontroller, soil moisture sensors, temperature sensors, a relay module, and a water pump. Continuously monitor soil moisture and activate irrigation when the moisture level falls below a predefined threshold. Stop the pump when the required moisture level is reached. Integrate Wi-Fi and a mobile application to display real-time sensor readings and send alerts to farmers. Explain hardware connections, software requirements, working principle, and expected benefits."

**Identified Requirements:**

| Requirement | Description |
|---|---|
| Sensor Monitoring | Collect soil moisture and temperature readings. |
| Controller | Use ESP32 to process sensor data. |
| Irrigation Control | Activate and deactivate the water pump automatically. |
| Communication | Use Wi-Fi to transfer sensor information. |
| Mobile Application | Display field conditions and alerts. |
| Expected Result | Reduce water wastage and improve irrigation efficiency. |

The reverse-generated prompt contains the main requirements needed to design the expected smart irrigation system.

**Evaluation:**

The model worked backwards from the target output and generated a prompt containing the main system requirements.

## 6. Graph Prompting

**Definition:**

Graph prompting uses graph structures to represent relationships between components, processes, or concepts. It helps AI models understand connections and dependencies between elements.

**Prompt:**

"Create a Mermaid flowchart representing the working process of an AI-powered smart agriculture system. Include an IoT soil moisture sensor, temperature sensor, microcontroller, AI analysis, irrigation decision, water pump, and farmer notification.

Include a decision node to check whether soil moisture is below 
# Result: The various types of Prompts are executed successfully with generated the report.
