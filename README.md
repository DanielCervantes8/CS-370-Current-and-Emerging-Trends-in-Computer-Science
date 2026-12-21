# CS-370-Current-and-Emerging-Trends-in-Computer-Science

## Pirate Intelligent Agent

### Project Overview

The objective of this project was to develop an intelligent agent capable of navigating a maze and reaching a treasure using deep Q-learning. The pirate was designed to learn how to navigate its environment through reinforcement learning rather than following a predetermined path. Throughout this project, I applied concepts involving neural networks, exploration and exploitation, experience replay, and reward-based decision-making using Python, TensorFlow, and Keras.

### What code was I given? What code did I create myself?

For this project, I was provided with starter code that established the maze environment, reward system, neural network architecture, experience replay functionality, and methods for testing the intelligent agent. My responsibility was to complete the Q-training algorithm that allowed the pirate to learn how to navigate the maze successfully.

I implemented the training process by incorporating an epsilon-greedy strategy to balance exploration and exploitation, storing and retrieving previous experiences, training the neural network, and periodically updating the target network. I also implemented conditions to reduce exploration as the agent improved and terminate training once it demonstrated successful navigation. My intelligent agent achieved a 100% rolling win rate at epoch 387, completed training in approximately 10.13 minutes, and successfully passed the completion check.

### What do computer scientists do and why does it matter?

Computer scientists use computational thinking, programming, algorithms, and mathematical concepts to develop solutions to complex problems. Their responsibilities extend beyond simply writing code because they must also consider how their solutions function, how efficiently they operate, and how they affect the people who use them.

Throughout this course, I gained a better understanding of how computer scientists can use artificial intelligence to solve problems that may be difficult to address through traditional programming alone. This matters because AI can be applied to various industries, including healthcare, cybersecurity, transportation, and software development. As technology continues to advance, computer scientists play an important role in ensuring that these systems are effective, reliable, and responsibly developed.

### How do I approach a problem as a computer scientist?

My approach to solving a problem begins with understanding the problem itself, identifying its requirements, and breaking it down into smaller, more manageable components. From there, I determine which algorithms, programming languages, and development tools would be most appropriate for developing a solution.

During this course, I learned the importance of experimentation and evaluating results rather than assuming that my initial implementation would be the most effective. For example, when developing my pirate intelligent agent, I had to consider how different training parameters, reward signals, and exploration strategies could affect the agent's performance. Testing and analyzing these results helped me better understand how to improve the solution. Moving forward, I plan to continue applying this structured and iterative approach to software development and other computer science projects.

### What are my ethical responsibilities to the end user and the organization?

As a computer scientist, I have an ethical responsibility to develop systems that protect user privacy, maintain security, and provide reliable functionality. I must also consider the potential consequences of the technology I develop, especially when artificial intelligence is involved in making decisions that could affect other people.

Throughout this course, I learned that an AI system achieving its intended objective does not necessarily mean that it is making appropriate or ethical decisions. Developers must consider issues such as algorithmic bias, transparency, accountability, and unintended consequences. My responsibility to an organization is to develop solutions that meet its requirements while maintaining professional and ethical standards. However, organizational objectives should not come at the expense of user safety, privacy, or well-being.

As someone pursuing a career in software development, I plan to apply these principles by prioritizing secure coding practices, thorough testing, transparency, and responsible AI development throughout my professional career.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook
- Deep Q-Learning
- Reinforcement Learning
- Neural Networks

## Project Results

| Performance Metric | Result |

| Final rolling win rate | 100% |
| Final training epoch | 387 |
| Training duration | 10.13 minutes |
| Final training loss | 0.0014 |
| Completion check | Passed |
| Treasure reached | True |
