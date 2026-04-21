📝 What to write in your paper

catogerical columns are encoded to get numerical values before modeling 

    1.The ‘job’ attribute was encoded using one-hot encoding to transform categorical values into binary numerical features. This was implemented using the OneHotEncoder function from the scikit-learn library, ensuring compatibility with machine learning pipelines. One category was dropped to avoid multicollinearity.

    2.The ‘marital’ feature is a nominal categorical variable with no inherent ordering. Therefore, one-hot encoding was applied to transform the categories into binary features. The "unknown" category was retained to preserve potential information rather than imputing or removing it. One category was dropped to avoid multicollinearity.

    3.“The categorical variable education was encoded using an ordinal mapping reflecting educational progression: illiterate (0), basic.4y (1), basic.6y (2), basic.9y (3), high school (4), professional course (5), and university degree (6). The unknown category was treated as a separate category to retain all available information. For robustness, a one-hot encoding approach was also tested, yielding consistent model performance.”

    4.“The default categorical variable, indicating whether a client has credit defaulted, contains three levels: no, unknown, and yes. For the primary analysis, an ordinal encoding was applied, mapping no → 0, unknown → 1, and yes → 2, reflecting increasing credit risk. This approach preserves the inherent order and allows models to capture risk progression. Additionally, a one-hot encoding scheme was evaluated to ensure robustness across model types, yielding consistent results.”

    “The categorical variables housing and loan, representing whether a client has a housing or personal loan, were encoded ordinally as no → 0, unknown → 1, and yes → 2, reflecting increasing financial liability. This preserves the natural order and allows models to capture potential risk differences. One-hot encoding was also tested for robustness, showing similar model performance.”

    “The contact variable, indicating the type of communication medium, was encoded as a binary variable: telephone → 0, cellular → 1. This simple encoding is appropriate for two-category features and maintains interpretability.”

    “The month variable was encoded using cyclic encoding to capture its periodic nature, transforming months into sine and cosine components. This preserves the continuity between December and January and allows models to better learn seasonal patterns.”

    “The day_of_week variable, representing the day a client was contacted, was encoded using one-hot encoding. This approach avoids imposing any artificial order between weekdays, allowing models to treat each day independently. The resulting binary columns indicate the presence of each weekday in the dataset.”`

    “The categorical variable education was encoded using an ordinal mapping reflecting educational progression: illiterate (0), basic.4y (1), basic.6y (2), basic.9y (3), high school (4), professional course (5), and university degree (6). The unknown category was treated as a separate category to retain all available information. For robustness, a one-hot encoding approach was also tested, yielding consistent model performance.”

    “The poutcome variable, indicating the outcome of a client’s previous campaign contact, was encoded ordinally: nonexistent → 0, failure → 1, and success → 2. This encoding captures the natural progression of prior engagement outcomes, preserving the informational relationship for predictive modeling. One-hot encoding was also evaluated, but ordinal encoding was preferred for its compactness and interpretability.”

