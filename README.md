# AI Travel Planner: Itinerary Agent

A sophisticated travel planning system that uses **LLM-based agents** and **Pydantic** to generate personalized, weather-aware, and budget-conscious vacation itineraries.

## Ì∫Ä Features
* **Automated Planning**: Generates day-by-day itineraries based on traveler interests and trip duration.
* **Weather Integration**: Automatically checks forecasts and avoids outdoor activities during inclement weather.
* **Budget Tracking**: Ensures the total cost of activities remains within the user's specified limit.
* **Self-Correction (ReAct)**: Uses a Reasoning-and-Acting cycle to revise plans based on feedback and automated evaluations.
* **Data Validation**: Uses Pydantic for strict type checking of all inputs and outputs.

## Ìª†Ô∏è Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Create and activate a virtual environment:**
   ```bash
   # Windows
   python -m venv .venv
   .\.venv\Scripts\activate

   # macOS/Linux
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install pydantic pandas openai
   ```

## Ì≥ã Usage
The project is structured around the `VacationInfo` and `TravelPlan` models.

## ÌøóÔ∏è Project Structure
* `VacationInfo`: Pydantic model for input data validation.
* `ItineraryAgent`: The core planning LLM agent.
* `ItineraryRevisionAgent`: A ReAct-based agent that uses tools to refine plans.

## Ìª°Ô∏è License
Distributed under the MIT License.
