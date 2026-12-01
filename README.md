# Group-3-Volunteer-Opportunity-Finder
Project Overview
*Problem -
    Who is affected?: New people who want to start volunteering.
    What specifically breaks down for them today?: Lack of ready available information, like what do I search or how is this something I         will enjoy.

Volunteers find it hard to get matched based on their location, interests, schedule, means of transportation, and ability level. Searching from different websites of organizations is time-consuming, and the general list of recommendations might suggest volunteer positions that are too far away, not available, inaccessible, or not related to the interest of the person.

The workflow developed in this lab solves the first part of the problem mentioned above, which is creating a relevant answer to the volunteer request. The current workflow fails when there is not enough information in the request. For instance, the request “I want to volunteer with animals” does not provide any location, favorite animal, schedule, transportation availability, or kind of activities. Without additional restrictions, the AI system will fill in the gaps and make recommendations that cannot be confirmed.

*AI Capability — 
    Which lab capability addresses the failure point: Text Generation
    Why does it fit?: It gets prompted and creates a list tailored to the users wants and needs. (in this case interests and locations)

   
In the project, we used text generation to solve this problem since it can generate a polished version of the request and highlight the pieces of information that are still missing. The text generation AI gets the volunteer request from the resident and a system instruction regarding the drafting policy, and then generates a short response. The AI will act as a drafting assistant and not as the decision maker.

Workflow — 
    What goes in: The AI prompt: 
    <img width="1624" height="106" alt="Project 3 Milestone 2  (1)" src="https://github.com/user-attachments/assets/71b9e887-6799-44b6-a6ea-febbcda4b96d" />
    and the User input:
    <img width="735" height="109" alt="Project 3 Milestone 2 " src="https://github.com/user-attachments/assets/22aa2a03-913b-49e8-abdd-f8c623938ada" />
    What does the AI do: The AI takes the user input and drafts a response within the confines of the prompt.
    What comes out: 3 opportunity list pertaining to location and interests.
    Who acts on the output?: The user by looking at the opportunity list and using the info to join those volunteer opportunities.

The workflow starts with the AI prompt that tells Gemini to write a short English response for the person looking for volunteer work opportunities. The user input contains their request, their location, and their interest in animal help. Gemini takes this information and generates a list of three possible volunteer opportunities suitable for the person. The user goes through this list and can contacts organizations based on this information.

Edge Case Test— One specific failure that you chose to address after edge case test:
    We tested the missing data edge case:
    <img width="858" height="68" alt="Project 3 Milestone 2  (2)" src="https://github.com/user-attachments/assets/74a24bdc-e854-41b6-a316-e63a6305185c" />
    <img width="1701" height="291" alt="Project 3 Milestone 2  (3)" src="https://github.com/user-attachments/assets/5e989d55-4eef-46b2-9900-8ac3fa9913e4" />

The test case was an example where the system lacked information. The input was, “I want to volunteer with animals,” but it did not include the user’s location or the tasks that user wanted to perform. This problem was resolved by modifying the system instructions where it asks the user for their location and interests before providing specific recommendations. The initial response also provided some general recommendations included local animal shelters, ASPCA, and wildlife rehabilitation centers, while also telling the user to verify volunteering opportunities at these places.

Oversight and Tradeoff — 
    Where does human review occur?: Checking that information given by the AI is accurate and helpful.
    What can be a tradeoff of using AI capability in your system (vs. human work)?: It generally finds the most widely available information     so though it can tailor responses to users, the pool of opportunities that it chooses from will be similar and surface level.

The human review occurs after the AI creates the list of the volunteer opportunities. The person reviewing checks if the information is correct, useful, and relevant to the area where the user is located as well as their interests. The tradeoff of using AI is that it is able to find easily accessible information and respond to the needs of the user, but it may use a rather small number of opportunities. Therefore, the information may be quite similar and not very detailed.
