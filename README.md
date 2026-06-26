#Customer Churn Analysis using Python and Statistical Techniques
    #Project Overview

        Customer churn is a critical challenge for telecom companies, as losing customers directly impacts revenue and growth. This project analyzes customer churn behavior using exploratory data analysis (EDA) and statistical techniques to identify the key factors influencing customer retention and churn.

        The objective is to uncover actionable business insights that can help improve customer retention strategies and reduce churn rates.
    
    #Business Problem
        Telecommunication companies face significant revenue losses when customers discontinue their services. Understanding the factors that contribute to customer churn enables organizations to take proactive measures to improve customer satisfaction and retention.

        This analysis aims to answer the following questions:

            Which customer groups are more likely to churn?
            Does contract type influence churn behavior?
            Are monthly charges associated with churn?
            How does customer tenure affect retention?
            What are the most common reasons customers leave?

    #Dataset Information
        Dataset: Telco Customer Churn
        Total Customers: 7,043
        Target Variable: Churn Label
        Yes = Customer Churned
        No = Customer Retained

    #Tools and Technologies
        Python
        Pandas
        NumPy
        Matplotlib
        Seaborn
        SciPy
        Jupyter Notebook

    #Visualizations
        #churn distribution
            ![Churn Distribution](visuals/churn_distribution.png)
        #contract type vs churn
            ![Contract vs Churn](visuals/contract_vs_churn.png)
        #Tenure vs Churn
            ![Tenure vs Churn](visuals/tenure_vs_churn.png)
        #Top Churn Reasons
            ![Top Churn Reasons](visuals/churn_reasons_top10.png)


    #Project Workflow
        Business Understanding
        Data Quality Audit
        Exploratory Data Analysis (EDA)
        Statistical Testing
        Business Insight Generation
        Recommendations

    #Exploratory Data Analysis
        The following analyses were performed:

            Churn distribution analysis
            Customer tenure distribution
            Monthly charges distribution
            Contract type vs churn analysis
            Internet service vs churn analysis
            Churn reason analysis

            Visualizations are available in the visuals/ folder.

    #Statistical Analysis
    #Contract Type vs Churn
        Chi-Square Test
            Chi-Square Statistic: 1184.60
            P-Value: 5.86e-258
        Conclusion
            There is a statistically significant relationship between contract type and customer churn. Customers with month-to-month contracts exhibit substantially higher churn rates compared to customers with one-year and two-year contracts.
    #Monthly Charges vs Churn
        Independent Samples T-Test
            T-Statistic: 18.41
            P-Value: 8.59e-73
        Conclusion
            Customers who churn tend to have significantly higher monthly charges than customers who remain with the company.

    #Key Findings
        Contract Type
            Month-to-month customers have the highest churn rate.
            Long-term contracts are associated with better customer retention.
        Internet Service
            Fiber optic customers show higher churn rates than DSL customers.
            Customers without internet service have the lowest churn rates.
        Monthly Charges
            Higher monthly charges are associated with increased churn risk.
        #Tenure
            New customers are more likely to leave.
            Long-tenure customers demonstrate stronger loyalty.
        #Customer Experience

            The most frequently reported churn reasons include:

                Attitude of support person
                Competitor offered higher download speeds
                Competitor offered more data
                Competitor made better offer
                Attitude of service provider

        #Business Recommendations
            Based on the analysis, the following recommendations are proposed:

                Improve customer support quality and responsiveness.
                Develop retention programs targeting month-to-month customers.
                Offer incentives to encourage longer-term contracts.
                Monitor and optimize pricing strategies.
                Enhance internet service offerings to remain competitive.
                Focus on retaining new customers during the early stages of their customer journey.

        #Conclusion
            This project demonstrates how exploratory data analysis and statistical testing can be used to identify key churn drivers in a telecom business. The results indicate that contract type, tenure, monthly charges, customer experience, and competitive market offerings significantly influence customer churn behavior.
