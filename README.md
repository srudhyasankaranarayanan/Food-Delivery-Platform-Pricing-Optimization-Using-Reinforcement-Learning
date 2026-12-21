# Food Delivery Platform Pricing Optimization Using Reinforcement Learning

## About the Project

This project focuses on developing a market simulation system that models two competing food delivery platforms, Swiggy and Zomato, to optimize their delivery fee strategies using Reinforcement Learning.

The system simulates customer demand based on the delivery fees selected by both platforms and calculates their revenue, operating costs, and profits.

Independent Q-Learning agents are implemented for both platforms. Through repeated interactions with the simulated market, the agents learn and improve their delivery fee strategies to maximize their rewards and profits.

## Objectives

1. To define two competing food delivery platforms and establish their business environment.
2. To identify possible delivery fee actions for both platforms.
3. To formulate a customer order demand model based on the delivery fees selected by both platforms.
4. To develop a market simulator that models customer demand, revenue, and profit under different pricing strategies.
5. To implement a Reinforcement Learning algorithm that enables both platforms to learn and optimize their delivery fee strategies through repeated interactions.
6. To evaluate the learning process, compare the rewards and profits of both platforms, and identify the optimal pricing strategy.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- Reinforcement Learning
- Q-Learning Algorithm

## Project Architecture

The project consists of the following major components:

### 1. Platform Definition

Two competing food delivery platforms are established:

- Platform A: Swiggy
- Platform B: Zomato

Both platforms compete for customers by selecting different delivery fees.

### 2. Delivery Fee Action Selection

Each platform can choose from five possible delivery fee actions:

- Rs. 10
- Rs. 20
- Rs. 30
- Rs. 40
- Rs. 50

These actions represent the available pricing strategies for both platforms.

### 3. Customer Demand Model

A customer demand model is developed to simulate how delivery fees influence customer preferences.

The model considers the delivery fees selected by both platforms and distributes the total customer demand between them.

Lower delivery fees generally attract more customers.

### 4. Market Simulation

The market simulator evaluates the performance of both platforms under different pricing strategies.

It calculates:

- Customer demand
- Revenue
- Operating costs
- Profit

The simulator provides the reward values used by the Reinforcement Learning agents.

### 5. Reinforcement Learning Using Q-Learning

Independent Q-Learning agents are developed for both platforms.

Each agent learns to select delivery fee actions based on the market state and received rewards.

The learning process involves:

- State observation
- Action selection
- Reward calculation
- Q-value updates
- Exploration and exploitation

Both platforms interact repeatedly with the simulated market to improve their pricing strategies.

### 6. Performance Evaluation

The learned strategies are evaluated by comparing:

- Average rewards
- Average profits
- Learning performance
- Q-values
- Optimal delivery fee selections

Graphs are generated to visualize the learning process and compare the performance of both platforms.

## Reinforcement Learning Parameters

| Parameter | Value |
|---|---:|
| Learning Rate | 0.1 |
| Discount Factor | 0.9 |
| Initial Epsilon | 1.0 |
| Minimum Epsilon | 0.01 |
| Epsilon Decay | 0.995 |
| Training Episodes | 1000 |
| Rounds per Episode | 20 |
| Total Market Interactions | 20000 |

## Project Structure

```text
Food-Delivery-Pricing-Optimization/
│
├── Food Delivery Platform Pricing Optimization Using Reinforcement Learning.ipynb
└── README.md
```

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/srudhyasankaranarayanan/Food-Delivery-Platform-Pricing-Optimization-Using-Reinforcement-Learning
```

### Step 2: Navigate to the Project Directory

```bash
cd Food-Delivery-Pricing-Optimization
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas matplotlib jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `Food Delivery Platform Pricing Optimization Using Reinforcement Learning.ipynb` and execute all code cells sequentially to train the Reinforcement Learning agents and evaluate their pricing strategies.

## Expected Outcomes

The project aims to:

- Simulate competition between two food delivery platforms.
- Understand the relationship between delivery fees and customer demand.
- Calculate revenue, operating costs, and profit under different pricing strategies.
- Train independent Reinforcement Learning agents using Q-Learning.
- Compare the learning performance and rewards of both platforms.
- Identify the delivery fee strategies learned by the agents.

## Applications

- Dynamic pricing optimization
- Food delivery market analysis
- Competitive business strategy simulation
- Customer demand modelling
- Reinforcement Learning applications in business decision-making

## Future Enhancements

- Introduce additional food delivery platforms.
- Consider customer preferences, delivery time, and service quality.
- Implement more advanced Reinforcement Learning algorithms.
- Introduce dynamic market conditions.
- Develop an interactive dashboard for real-time pricing simulations.
- Compare different pricing strategies under varying market conditions.

## Conclusion

This project demonstrates how Reinforcement Learning can be applied to competitive pricing optimization in the food delivery industry.

By combining customer demand modelling, market simulation, and independent Q-Learning agents, the system provides a simulated environment in which two competing platforms can learn and evaluate their delivery fee strategies.

The project highlights the potential of Reinforcement Learning in supporting data-driven pricing decisions and competitive business strategy optimization.

---

## Author

**Srudhya Sankaranarayanan**
