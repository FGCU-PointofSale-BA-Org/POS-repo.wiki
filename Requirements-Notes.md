# General Requirement Statement Notes
Requirements generation is the method of creating specific statements that dictate how a piece of software should function, look, operate, and perform. When generating a requirement, there are standards as to what makes a requirement sufficient for inclusion in the documentation of the product being developed. There is certain formatting that is required so that the produced requirements are clear, concise, specific, necessary, and unambiguous to avoid confusion when a product manager is leading developers to program a piece of software for a client/stakeholder. These requirements should be categorized, given a version number, and further abide by all formatting guidelines created by IEEE to ensure a high level of professionalism and effectiveness.

## Product and Process Requirements
Product and process requirements are different in the way that one is for what the product should be (the descriptions and definitions of certain features of the software) and the other is detailing how the development of the software should be done (the software being produced using an AGILE method). The product requirements can lead to developing process requirements in certain ways.

## Functional and Nonfunctional Requirements
With functional and non-functional requirements, the main difference is that the former describes how the product will work while the latter will constrain how it will work. For example, a functional requirement could say that a car must have a radar system that will apply the brakes to avoid a collision, whereas the nonfunctional requirement will dictate the accuracy of the sensors used in the system.

## Requirements Construct

Developing requirements need to accurately capture the needs of stakeholders. Any requirement should set up what the software product needs to accomplish in order to solve a problem, achieve an objective, or address stakeholder needs. It should be qualified by measurable conditions, have constraints, and define how the system will perform when used by a specific stakeholder or group of stakeholders. A single requirement should focus on one group at a time. Requirements should always be clear and verifiable.

Simply put, a requirement is "a statement that translates or expresses a need and its associated constraints and conditions."

There are many ways to develop requirements, but some of the more common methods are using condition-action tables or use cases. Agreeing on specific keywords and terms when developing the requirements so that everyone on the development team is on the same page. Examples of such stipulations are: requirements are mandatory and binding; the requirements should use the word "shall;" non-requirements will use words like "are", "is", and "was;" statements of fact, futurity, or purpose are not mandatory and use the word "will;" preferences or goals are desired and use "should" to showcase that they are not requirements.

Conditions and constraints are important parts of a requirement. Conditions are specific attributes that need to be measured in order to meet the requirement, while constraints limit the design or implementation of the system. In agile development, requirements may be expressed using user stories, without using the word "shall". It's important to define all terms related to requirements engineering and apply them consistently throughout the development process.

## Characteristics of Individual Requirements
When developing individual requirements, they must meet certain characteristics in order to be considered valid. These characteristics are as follows:

Necessary - For a requirement to be necessary, that means that the requirement is not superfluous. It should serve a purpose and provide guidance that could otherwise not be found in other requirements. It is currently relevant and not obsolete with the passage of time.

Appropriate - The requirement must have the right amount of detail and have the specific intent for the level of the entity being referred. It should not be too broad or too specific.

Unambiguous - The requirement should be clear and concise to not cause confusion. There should only be one interpretation of the requirement.

Complete - The requirement should be able to describe everything that the feature, usage, quality factor, etc. should be in order to meet the need of the entity.

Singular - There is one requirement explaining one capability, characteristic, or constraint.

Feasible - This means that the requirement must be capable of being achieved within the allotted timeframe with the provided resources.

Verifiable - The requirement must be written in such a way that the completion of the product feature is able to be proven to the customer's satisfaction. Measurability is able to enhance verifiability.

Correct - Able to accurately represent the need of the entity that is purchasing the product.

Conforming - The requirement must conform to the standard template set out by IEEE.

## Requirements Language Criteria
Requirements should state the needs, not how they will be implemented. This means that it will need to have the definition of "what" the product will provide and not the design will be made. Once the requirement is created and deployed throughout the different levels of the system, it can then be decided how the design and implementation of the requirement will be put forth. As stated, this is an iterative and recursive process of the application of requirements. It should not be written with vague wording or general terms as this will cause different interpretations to rise when developing the code. The following are terms (with examples) to avoid when writing requirements:

Superlatives - Using words that describe the product/feature/etc. in a qualitative opinion.
"The best method must be used to write a recursive function."

Subjective Language - Wording that can be interpreted by others in many different ways.
"The app shall be user-friendly to enhance use."

Vague Pronouns - Using words such as it, this, or that.
"It should be a good program."

Ambiguous Terms (Adverbs/Adjectives) - Words such as "almost always," "significant," and "minimal" should not be used as they are not specific enough in value.
"Software crashes should be minimal."

Ambiguous Logical Statements - Should not use the word "or" and should not provide "and/or" passages.
"The search bar will show profiles and/or groups."

Open-ended Terms - Phrases that do not hold any verifiability.
"Servers will provide 90% uptime as a minimum."

Comparative Phrases - Should not have comparisons included in requirements.
"This application will be of higher quality than Facebook."

Loopholes - Phrases that allow for the requirement to not be fulfilled due to criteria allowing avoidance.
"If possible, all traffic will be routed through the closest server to the user."

Totality Terms - Any term that will cause the requirement to imply "all/nothing/every/none" wordage.
"All posts will need to pass review by AI content moderators."

Incomplete References - Requirements must be able to be referreced for future callback during development.

## Requirements attributes
Descriptive attributes should be used to define identifying relevant requirements so that it will be helpful to understand/manage the requirements produced.

Per Section 5.2.8.2, important example attributes are:
Identification - The requirement will have a unique identifier to label the requirement throughout the SLDC of the product. This will never change or be reused even if the requirement changes or if the identified requirement is deleted.

Version Number - The version number associated with the requirement is used to ensure that, as the product develops and the requirement adjusts to fit the need, it can be correctly referred to by the version that all developers are currently working towards.

Owner - The owner is the person or element of the organization that has the proper authority to alter the requirement, report the status, and discuss things about the requirement.

Stakeholder Priority - This is the priority that the stakeholder has placed on the requirement. This is done to ensure that the highest prioritized items are considered first.

Risk - Each requirement shall have a risk value associated with it based on a number of factors. Requirements are at risk of failing if they do not adhere to the standards of requirement creation per IEEE.

Rationale - The rationale refers to the "why" a requirement is needed. This justifies its need to be included in the set of requirements.

Difficulty - The difficulty should be included for each requirement to annotate the context of breadth and affordability.

Type - Type will represent the intent and properties of the requirement. A type attribute allows for categorizing requirements into groups.

# Sample Requirement Statement
BLOGR shall be a decentralized NOSTR client that allows the user to write long-form "blog" style posts formatted for standard laptop and desktop web browsers. [Risk: Medium]

## Characteristics of this individual requirement
Necessary - This requirement is necessary as it is the bedrock for the formation of the product. It clearly states the product's intended purpose for what the product will do.

Appropriate - There is enough detail to describe what the product will do, but does not overexplain how the product will work. 

Unambiguous - The requirement is short and simple with descriptive wording to describe what the product will do.

Complete - The requirement states everything that the product will do in order to be a blogging client.

Singular - The one capability explained is that it will be a long-form blogging client.

Feasible - The product can be scaled up or down based on the avaliable timeframe and resources. With it being FOSS, there can be other developers worldwide working on the software alongside the core developers.

Verifiable - The requirement can be verified to have been completed when it is capable of writing long-form blog posts formatted to a standard web browser on a laptop or desktop computer. 

Correct - There are no long-form Nostr clients currently on the market. All clients at the moment are focused on short Twitter-esque posts.

Conforming - The requirement fits the standard of IEE to have a [Subject][Action][Constraint/Action].

## Requirements Language Criteria
The requirement produced does noth have ambiguous, vague, subjective, or superlative terms in its statement. It is atomic describing the single purpose of the product to be used for writting blogs on a developed Nostr client. It does not use comparative phrasing such as "better than Tumblr" as that is an opinion and holds no value for such statement. 

## Requirements attributes
Identification: [BLOGR-Func-001]
Stakeholder Priority: [Priority: 2]
Type: Product Requirement
This requirement states a feature of the product and describes how it will be used to interact with the product.