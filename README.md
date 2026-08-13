### Hi there - I'm Sammi! 🚵 🏸 🎷 👩‍💻

I'm currently a trainer on the [Health Service Modelling Associates Programme](https://hsma.co.uk).

I was previously a data analyst, and later data scientist, in a mental health trust in the NHS. 

I completed my BA in Biological Sciences at the University of Oxford in 2011-14, and my MSc in Health Data Science at the University of Exeter in 2020-21, with a focus on web app development for healthcare service improvement.

I'm currently working on
- setting up a community-owned Atlas of useful tools, packages, projects, techniques and graphs for people working in healthcare services in the UK: [atlas.hsma.co.uk](https://atlas.hsma.co.uk)
<img height=400 alt="image" src="https://github.com/user-attachments/assets/df69d03f-a3f9-4ce8-9a37-e6fb0a87a6d7" />
  
- animated outputs for discrete event simulation event logs
    - find my package [**vidigi**](https://github.com/hsma-tools/vidigi) on [PyPi](https://pypi.org/project/vidigi/)
    - view the [documentation](https://sammirosser.com/vidigi/vidigi_docs/) and [source code](https://github.com/Bergam0t/vidigi)
    - read the [paper](https://www.tandfonline.com/doi/full/10.1080/17477778.2026.2663849) in the Journal of Simulation

    <img src="https://github.com/user-attachments/assets/ce1b1959-f499-4d60-a0cc-353180c61d87" height="300">
    <img src="https://github.com/user-attachments/assets/20351bbf-2985-438b-8d1f-e56cebd8bde1" height="300">
    <img src="https://github.com/user-attachments/assets/ab9c16ac-0a3a-4521-ab8b-56a3fefdc11a" height="450">

- making it easier to solve facility location projects - check out my package [**lokigi**](https://github.com/hsma-tools/lokigi) (early WIP!)
- open-source teaching materials on
  - python for beginners
    - [book](https://hsma-programme.github.io/hsma6_intro_to_python_book/)
  - discrete event simulation for healthcare pathway simulation
    - [book](https://hsma-programme.github.io/hsma6_des_book/)
    - [interactive playground](https://hsma-programme.github.io/Teaching_DES_Concepts_Streamlit/)
  - geographical visualisation, travel time lookups and service location optimisation
    - [book](https://hsma-programme.github.io/hsma6_geographic_optimisation_and_visualisation_book/intro.html)
    - [sessions](https://hsma.co.uk/hsma_content/modules/current_module_details/3_geographic_modelling_visualisation.html)
  - web app development with Streamlit
      - [book](https://webapps.hsma.co.uk)
      - [session 1 - introduction to Streamlit; displaying dataframes, charts and maps; getting user input; laying out apps with tabs, columns and expanders](https://github.com/hsma-programme/h6_7b_web_apps_1)
      - [session 2 - discrete event simulation apps, multipage apps, theming, run buttons, caching, partial reruns, session state, deployment](https://github.com/hsma-programme/h6_7c_web_apps_2)
  - [reproducible outputs with Quarto](https://hsma.co.uk/hsma_content/modules/current_module_details/8_modern_analytics.html)
  - and more...   

## Favourite things to work with

My current favourite things to work with are
- [Streamlit](https://streamlit.io/) (particularly serverless deployment with the amazing [stlite](https://github.com/whitphx/stlite) package)
  - Check out my package [stlitepack](https://github.com/hsma-tools/stlitepack) on [PyPi](https://pypi.org/project/stlitepack/) if you want to convert streamlit apps to stlite apps easily 
- [Quarto](https://quarto.org/) and the fantastic [webexercises](https://github.com/Bergam0t/webexercises), [quarto-pyodide](https://github.com/coatless-quarto/pyodide) and [quarto-stlite](https://github.com/whitphx/quarto-stlite) extensions for adding interactivity to Quarto ebooks 
  - I built the new HSMA website in Quarto! Check out the code [here](https://github.com/hsma-programme/hsma_site) and the site at [hsma.co.uk](https://hsma.co.uk)
  - All of our [course books](https://hsma.co.uk/hsma_content/books/books.html) use Quarto!
  - Check out my Quarto filters [quarto-value-box](https://github.com/Bergam0t/quarto-value-box), [quarto-focus-list](https://github.com/Bergam0t/quarto-focus-list) and [quarto-splide-carousel](https://github.com/Bergam0t/quarto-splide-carousel)

## Chat with me!

I'd love to chat about
- how to use routinely collected data better to improve mental healthcare services
- how to make it easier for analysts and data scientists to securely deploy custom web apps in their organisations
- improving data literacy in the NHS and helping stakeholders understand the amazing potential of R, Python, advanced analytics, operational research and data science
- how to teach coding, data science and operational research effectively

## Past Projects

Here are a couple of other things I've created that are looking for someone to take over.

### Health and Social Care Service Use Timelines (Theographs/Pearn Charts) for PowerBI
[This custom PowerBI visual](https://github.com/Bergam0t/community_service_timelines) takes a simple, routinely collected dataset of patient history and displays it in a clear format. 

Long-term referrals as well as individual interactions with services can be shown, with customisable tooltips, allowing clinicians to get an overview of a patient's history in a quick glance and spot repeated patterns of service interaction. Designed initially for use in mental health services, where clients can have more than a decade of data, thousands of contacts, and systems which display these details as rows of text rather than in a way that allows easy interpretation.

![image](https://github.com/Bergam0t/Bergam0t/assets/29951987/d8434477-7ea3-4043-93b8-7bb8ab5d98c7)

A [second visual](https://github.com/Bergam0t/inpatient_timelines) is designed specifically for non-overlapping data, such as ward stays.

![image](https://github.com/Bergam0t/Bergam0t/assets/29951987/7623cde5-cc5c-4572-a856-db0c569ce94e)


### SPC charts for PowerBI (based on code from the NHSRPlotTheDots project)
[This custom PowerBI visual](https://github.com/Bergam0t/nhs_ptd_power_bi) allows SPC charts to be created within PowerBI that automatically adhere to the making data count guidance. 

![image](https://github.com/Bergam0t/Bergam0t/assets/29951987/9400203f-927c-471e-b56c-179576ae931a)

Extensive customisation is available through built-in menus. 
Multiple output types are possible, including faceted graphs, metric cards, and several summary tables.


## A note about AI usage in my code

I've been coding for over ten years, love the act of coding, and have significant concerns about the ethics and environmental impact of AI. However, I can't deny its utility as a solo maintainer when it comes to making all the features I want to include in my projects a reality. I hope you find my projects useful enough to help offset some of the downsides of AI, and will use them to help do some good in the world, or at least use them to claw back some of your time so you can spend more of it enjoying being human. For my part, I will continue to use AI critically and carefully, and try to make environmentally-conscious choices in my personal life to try and balance the scales.
