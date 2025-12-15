# Reinforcement-Learning-Q-Learning-in-5x5-Grid-World
This repository contains a Reinforcement Learning project that implements the Q-Learning algorithm to train an agent in a 5x5 Grid World environment. The goal is for the agent to navigate from a starting point to a target destination while avoiding obstacles.

## Team Members
* Nukri Munjishvili
* Saba Macharashvili
* Guram Kharatishvili

## Project Overview
The project simulates a discrete environment (Grid World) where an agent must learn the optimal path through trial and error. The problem is modeled as a Markov Decision Process (MDP).

### Key Objectives:
1.  Define the environment (States, Actions, and Rewards).
2.  Implement the Q-Learning algorithm.
3.  Train the agent to find the shortest path to the goal.
4.  Visualize the learned policy and path.

## Technical Details

### Libraries Used
* **Python** (Core language)
* **NumPy** (For matrix operations and Q-Table management)

### MDP Formulation
* **States:** The environment consists of a 5x5 grid, resulting in 25 possible states represented by coordinates `(x, y)`.
* **Actions:** The agent can perform 4 actions: Up, Down, Left, Right.
* **Rewards:**
    * Positive reward for reaching the Goal.
    * Negative reward (penalty) for hitting an obstacle.
    * Small negative reward per step to encourage the shortest path.

### Algorithm
The project uses **Q-Learning**, an off-policy temporal difference learning algorithm. The agent maintains a **Q-Table** which is updated iteratively based on the Bellman equation. Over time, the agent learns the maximum expected future reward for each action at each state.

## Results
After training, the agent successfully converges to an optimal policy. The notebook output demonstrates the "Learned Path," showing the sequence of coordinates the agent takes to travel from the start state to the goal state efficiently, avoiding all defined obstacles.

## How to Run
1.  Ensure Python and NumPy are installed.
2.  Open `ProjectCode.ipynb` in Jupyter Notebook or Google Colab.
3.  Run the cells sequentially to initialize the environment, train the agent, and view the results.

---

# Reinforcement Learning: Q-Learning (Georgian Version)

# განმტკიცებითი სწავლება: Q-Learning 5x5 სამყაროში

ეს რეპოზიტორია მოიცავს განმტკიცებითი სწავლების (Reinforcement Learning) პროექტს, სადაც რეალიზებულია Q-Learning ალგორითმი. პროექტის მიზანია, აგენტმა ისწავლოს ოპტიმალური გზა 5x5 უჯრიან სამყაროში, მიაღწიოს მიზანს და თავი აარიდოს დაბრკოლებებს.

## ჯგუფის წევრები
* ნუკრი მუნჯიშვილი
* საბა მაჭარაშვილი
* გურამ ხარატიშვილი

## პროექტის მიმოხილვა
პროექტი ახდენს დისკრეტული გარემოს სიმულაციას, სადაც აგენტი ცდისა და შეცდომის მეთოდით სწავლობს. ამოცანა მოდელირებულია როგორც მარკოვის გადაწყვეტილების პროცესი (MDP).

### ძირითადი მიზნები:
1.  გარემოს განსაზღვრა (მდგომარეობები, ქმედებები, ჯილდოები).
2.  Q-Learning ალგორითმის იმპლემენტაცია.
3.  აგენტის გაწვრთნა უმოკლესი გზის საპოვნელად.
4.  ნასწავლი გზის ვიზუალიზაცია.

## ტექნიკური დეტალები

### გამოყენებული ბიბლიოთეკები
* **Python**
* **NumPy** (Q-ცხრილისა და მატრიცული ოპერაციებისთვის)

### MDP ფორმულირება
* **მდგომარეობები (States):** გარემო არის 5x5 ბადე, რაც ქმნის 25 შესაძლო მდგომარეობას `(x, y)` კოორდინატებით.
* **ქმედებები (Actions):** აგენტს აქვს 4 შესაძლო სვლა: ზევით, ქვევით, მარცხნივ, მარჯვნივ.
* **ჯილდოები (Rewards):**
    * დადებითი ჯილდო მიზნის მიღწევისთვის.
    * უარყოფითი ჯილდო (ჯარიმა) დაბრკოლებაზე შეჯახებისთვის.
    * მცირე უარყოფითი ჯილდო თითოეულ ნაბიჯზე, რათა აგენტმა აირჩიოს უმოკლესი გზა.

### ალგორითმი
გამოყენებულია **Q-Learning**, რაც წარმოადგენს Off-policy ალგორითმს. აგენტი ქმნის და ანახლებს **Q-Table**-ს (Q-ცხრილს) ბელმანის განტოლების საფუძველზე. ეპოქების განმავლობაში აგენტი სწავლობს მაქსიმალურ მოსალოდნელ ჯილდოს თითოეული ქმედებისთვის კონკრეტულ მდგომარეობაში.

## შედეგები
სწავლების პროცესის დასრულების შემდეგ, აგენტი წარმატებით პოულობს ოპტიმალურ სტრატეგიას. კოდის შედეგებში ნაჩვენებია "ნასწავლი გზა" (Learned Path) — კოორდინატების მიმდევრობა, რომლითაც აგენტი საწყისი წერტილიდან მიზნამდე დაბრკოლებების გვერდის ავლით მიდის.

## გაშვების ინსტრუქცია
1.  დარწმუნდით, რომ დაინსტალირებული გაქვთ Python და NumPy.
2.  გახსენით `ProjectCode.ipynb` ფაილი Jupyter Notebook-ში.
3.  გაუშვით სელები თანმიმდევრობით.
