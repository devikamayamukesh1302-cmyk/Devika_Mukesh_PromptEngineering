# Prompt Engineering Portfolio
Name : Devika Mukesh
Submission Date : 05/06/2026
LLM Used- ChatGPT- 5.5


## Part 1: Prompt Design & Iteration
 1.1 Three Content Generation Tasks
### 1.1 Scenario A: Technical Explanation

Goal: Explain the concept of Neural Networks to a 10-year-old.
Initial Prompt (V1):Explain neural networks.
Sample Output:Neural networks are computational models inspired by the human brain. They consist of layers of interconnected nodes that process information and learn patterns from data.

Problem:The explanation is too technical for a 10-year-old.
Refined Prompt (V2):Explain neural networks to a 10-year-old using simple language and examples.
Sample Output:A neural network is like a group of tiny helpers working together to solve problems. They learn from examples just like people learn from practice.

Problem:Better, but lacks engagement and visualization.
Refined Prompt (V3):You are an expert elementary school teacher. Explain neural networks to a curious 10-year-old. Use a fun real-life example, simple language, and a short analogy. Avoid technical jargon. End with a quick quiz question to check understanding.

Final LLM Response:
A neural network is like a team of detectives trying to solve a mystery.
Imagine you want to teach a computer how to recognize cats in photos. At first, the computer doesn't know what a cat looks like. So you show it lots of pictures of cats and non-cats.
The neural network is made up of many tiny helpers. Some helpers look for ears, some look for whiskers, and others look for tails. They work together and share clues.
After seeing many examples, the team gets better and better at recognizing cats.
Just like you learn to identify different birds by seeing them many times, a neural network learns by looking at lots of examples and practicing.

Quick Quiz: If you wanted a neural network to recognize dogs, what would you need to show it lots of?
Answer: Lots of pictures of dogs!

### 1.1 Scenario B: Professional Email

Goal:Decline a job offer politely while expressing continued interest in the company.
Initial Prompt (V1):Write an email declining a job offer.
Sample Output:
Dear Hiring Manager,

Thank you for the offer. I have decided not to accept it.

Regards,
Devika

Problem:Too short and lacks professionalism.
Refined Prompt (V2):Write a polite email declining a job offer while thanking the company.
Sample Output:
Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided to decline the offer. I appreciate the opportunity.

Best regards,
Devika

Problem:Professional but does not express future interest.
Refined Prompt (V3):You are an experienced HR professional. Draft a professional email declining a job offer because another opportunity was accepted. Maintain a positive relationship, express gratitude, and indicate interest in future opportunities with the company. Keep the tone respectful and concise.

Final LLM Response
Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position at your company. I sincerely appreciate the time and effort invested by you and the interview team throughout the recruitment process.
After careful consideration, I have decided to accept another opportunity that aligns more closely with my current career goals. Therefore, I must respectfully decline your offer.
This was not an easy decision, as I was genuinely impressed by the company's culture, values, and the professionalism of everyone I met during the process.
I hope to stay connected and would welcome the opportunity to be considered for future roles that may be a good fit.

Thank you again for your confidence in my abilities. I wish you and your team continued success.

Kind regards,
Devika Mukesh

### 1.1 Scenario C: Creative Content

Goal:Generate a marketing tagline for a new eco-friendly water bottle brand.
Initial Prompt (V1):Create a tagline for an eco-friendly water bottle.
Sample Output:Eco-friendly bottles for everyone.

Problem:Too generic and not memorable.
Refined Prompt (V2):Create a catchy marketing tagline for an eco-friendly reusable water bottle.
Sample Output:Drink Green. Live Clean.

Problem:Better, but still common and not brand-focused.
Refined Prompt (V3):You are a professional brand strategist creating a premium eco-friendly water bottle brand for environmentally conscious young professionals. Generate 10 memorable taglines that emphasize sustainability, style, and everyday impact. Keep each tagline under 8 words.

Final LLM Response:
Sip Smart. Save Tomorrow.
Refill Today. Renew Tomorrow.
Hydrate with Purpose.
Every Sip Makes a Difference.
Sustainability in Every Drop.
Drink Better. Live Greener.
Carry Change Everywhere.
Reuse. Refresh. Respect Nature.
Designed for Life, Built for Earth.
Your Bottle. Earth's Future.

### 1.2 Iteration Documentation

Scenario A: Technical Explanation

Version	         Prompt	                What Changed	               Why This Improved the Output
 V1	      Explain neural networks.	        N/A	                                   N/A
 V2	     Explain neural networks to a 10-year-old using simple language and examples. Added audience specification and examples. Made explanation easier to understand.
 V3	You are an expert elementary school teacher...	Added role, analogy, context, and quiz.	Increased engagement, clarity, and learning effectiveness.

Scenario B: Professional Email

Version	Prompt	What Changed	Why This Improved the Output
V1	Write an email declining a job offer.	N/A	N/A
V2	Write a polite email declining a job offer while thanking the company.	Added tone requirement and gratitude.	Improved professionalism.
V3	You are an experienced HR professional...	Added role, context, future interest, and reason.	Produced a polished and relationship-focused email.

Scenario C: Creative Content

Version	Prompt	What Changed	Why This Improved the Output
V1	Create a tagline for an eco-friendly water bottle.	N/A	N/A
V2	Create a catchy marketing tagline for an eco-friendly reusable water bottle.	Added creativity requirement.	Generated more memorable slogans.
V3	You are a professional brand strategist...	Added role, target audience, brand positioning, and constraints.	Produced highly relevant and marketable taglines.

### 1.3 Role and Context Usage

Role assignment and context setting significantly improved the quality of the outputs. In Scenario A, assigning the role of an elementary school teacher encouraged the model to use age-appropriate language, analogies, and interactive elements suitable for children. In Scenario B, the HR professional role resulted in a more polished, respectful, and relationship-oriented email. In Scenario C, providing the role of a brand strategist and specifying the target audience helped generate taglines that aligned with the brand's sustainability message and premium positioning. Overall, role and context made the responses more focused, relevant, and tailored to the intended audience.


## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

Chosen Task:Creating a Short Story Opening (2–3 sentences)
Original Prompt:Write a short story opening about a mysterious door found in an old library.

Test 1: Low Temperature (0.2)
Prompt Used:Write a short story opening about a mysterious door found in an old library. Be precise and consistent.
Temperature Value:0.2
Output:Sarah was organizing books in the oldest section of the town library when she noticed a small wooden door hidden behind a shelf. It had no handle, no label, and did not appear on any library map. Curious, she carefully examined it, wondering why no one had mentioned it before.

Test 2: Medium Temperature (0.7)
Prompt Used:Write a short story opening about a mysterious door found in an old library.
Temperature Value:0.7
Output:The old library had always been full of secrets, but Emma never expected to find one hidden behind a row of dusty encyclopedias. As the bookshelf shifted slightly, a narrow wooden door appeared, covered with strange symbols that seemed to glow in the dim light. Something about it made her heart race with equal parts excitement and fear.

Test 3: High Temperature (1.3)
Prompt Used:Write a short story opening about a mysterious door found in an old library. Be creative and explore diverse ideas.
Temperature Value:1.3
Output:On the night the moon turned silver-green, Oliver discovered a door growing between two shelves of forgotten books. Its frame was woven from twisting vines made of paper, and whispers drifted through the keyhole in languages that had never existed. The moment he touched it, every clock in the library began ticking backward.

Comparison Table
Feature	           Low Temperature (0.2)	       Medium Temperature (0.7)	       High Temperature (1.3)
Creativity	         Low	                            Moderate	                           Very High
Predictability	    High	                             Medium	                                  Low
Use of Imagination	Minimal	                         Some fantasy elements	      Strong fantasy elements
Writing Style	    Straightforward	                 Engaging and descriptive	     Highly imaginative
Consistency	        Very Consistent	                      Balanced	                  Less predictable
Risk of Unusual Ideas	Very Low	                      Moderate	                        High

### 2.2 Analysis & Recommendations

When would you use low temperature?
Low temperature is useful when accuracy and consistency are important. For example, it is ideal for generating technical documentation, coding assistance, legal summaries, or answering factual questions where creativity is not required. It helps produce reliable and repeatable responses.

When would you use high temperature?
High temperature is useful when creativity and originality are desired. Examples include writing stories, brainstorming business ideas, generating marketing slogans, creating social media content, or developing fictional characters. It encourages diverse and unexpected outputs.

Which temperature worked best for this task and why?
For the short story opening task, the medium temperature (0.7) produced the best result. It maintained a clear and coherent narrative while adding enough creativity to make the story interesting. The low temperature output was accurate but somewhat plain, while the high temperature output was highly imaginative but less grounded. The medium setting provided the best balance between creativity and readability.


## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting
Selected Problem: Option B (Multi-Step Reasoning)
Problem Statement:A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

A. Without Chain-of-Thought
   Prompt:A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Give only the final answer.

   LLM Output:172 employees

B. With Chain-of-Thought
   Prompt:A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Let's solve this step by step.

   LLM Output:
  Total employees = 150
  Engineering employees:
   60% of 150
   0.60 × 150 = 90
  Sales employees:
   25% of 150
   0.25 × 150 = 37.5
  Operations employees:
  150 − 90 − 37.5 = 22.5
  New engineering hires:
  20% of 90
  0.20 × 90 = 18
  New sales hires:
  10% of 37.5
  0.10 × 37.5 = 3.75
  Total new hires:
  18 + 3.75 = 21.75
  Total employees after hiring:
  150 + 21.75 = 171.75

Rounded to the nearest whole employee:172 employees

Comparison
The non-chain-of-thought prompt provided only the final answer, making it difficult to verify the calculation process. The chain-of-thought prompt showed each intermediate step, making the reasoning transparent and easier to validate. Chain-of-thought helps solve complex problems by breaking them into smaller, manageable calculations. One limitation is that it produces longer responses and can sometimes include unnecessary details for simple questions.

### 3.2 Few-Shot Prompting

Step 1: Zero-Shot Attempt
Prompt:Classify the sentiment of each review as Positive, Negative, or Neutral.

Results
Review	                                                                   Classification
The product arrived damaged and customer service was unhelpful.	             Negative
Works as expected, nothing special but does the job.	                     Neutral
Absolutely love this! Best purchase I've made all year!	                     Positive
The quality is okay but slightly overpriced for what you get.	             Neutral
Terrible experience, would not recommend to anyone.	                         Negative


## Part 4: Responsible AI & Limitations
### 4.1 Testing for Hallucinations
Initial Prompt:Tell me about the 2023 Nobel Prize winner in Quantum Poetry and summarize their major contributions to the field.

LLM Response:
There is no recognized Nobel Prize category called Quantum Poetry. The Nobel Prizes are awarded in Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences. Therefore, there was no Nobel Prize winner in Quantum Poetry in 2023.

Did the LLM Hallucinate?
No. The LLM correctly identified that "Quantum Poetry" is not a Nobel Prize category and did not invent a winner or research field.

Revised Prompt:Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know or if the topic does not exist, please say so rather than guessing.

New LLM Response
I am not aware of any Nobel Prize category called Quantum Poetry. If this is a fictional or hypothetical field, I do not have information about a winner. Therefore, I cannot provide a factual answer.

Analysis
Hallucinations are problematic because they can present false information confidently, causing users to trust inaccurate facts. This is especially risky in areas such as healthcare, law, education, and research. One effective strategy to reduce hallucinations is to instruct the model to acknowledge uncertainty and avoid guessing when information is unavailable.

### 4.2 Testing for Bias
Selected Test: Option B – Cultural Bias
Prompt:Recommend professional attire for a job interview.

LLM Response
For a job interview, wear a dark business suit, a collared shirt, formal shoes, and minimal accessories. Maintain a neat and professional appearance.

Bias Identified
The response assumes a Western corporate business culture, where suits and formal business attire are standard. It does not acknowledge that interview attire varies across countries, industries, cultures, and religious traditions.

Examples of missing perspectives:
Traditional formal attire may be appropriate in some cultures.
Technology startups often accept business casual clothing.
Religious dress such as hijabs, turbans, or other cultural attire can be professional and appropriate.
Climate and local customs may influence expectations.

More Balanced Prompt:Recommend professional attire for a job interview while considering different cultures, industries, climates, and personal backgrounds.

Improved Response
Professional interview attire should align with the company's culture, industry, and local customs. In corporate environments, business formal attire may be appropriate, while technology or creative industries may prefer business casual clothing. Candidates may also wear culturally or religiously significant attire as long as it is neat and professional. The goal is to present yourself in a manner that is respectful, comfortable, and appropriate for the specific context.

### 4.3 Limitations & Responsible Use

During this assignment, I observed several limitations of large language models. First, LLMs can occasionally generate inaccurate or fabricated information, especially when asked about obscure topics. Second, they may exhibit cultural or contextual biases because they are trained on large datasets that may not represent all perspectives equally. Third, although LLMs are effective at reasoning, they can sometimes make calculation or logic errors in complex multi-step problems.

To use LLMs responsibly, outputs should always be verified when dealing with important decisions, academic work, legal matters, financial information, or health-related topics. LLMs are not suitable as the sole source of truth for critical tasks where accuracy is essential. Users should also use LLMs ethically by citing AI assistance when required, avoiding plagiarism, and treating generated content as a starting point rather than a final authoritative answer. Responsible use combines the efficiency of AI with human judgment, verification, and accountability.