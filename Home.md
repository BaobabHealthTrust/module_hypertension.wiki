How It Works

The HTN module will be implemented in phases according to age. To begin with, only patients above 60 years will be screened. Over time this age threshold will be reduced. To facilitate this, a configuration was added to NART which will allow users to set the age threshold for screening of patients.

When a patient who is above the age threshold comes to the clinic, the vitals clerk will be prompted to check blood pressure. If the blood pressure is normal, the client will proceed with the ART consultation as normal. This patient will not have their blood pressure checked again until a year has elapsed. If the blood pressure was high, the nurse will be alerted at the end of the consultation that the patient had high blood pressure and will be prompted to measure the blood pressure again. 

If the second measurement is normal, the consultation will continue without further interaction with the HTN enhancement. If the second blood pressure measurement is also high, the nurse is redirected to the BP management screen from which the can select one option among the following:

a) Give lifestyle advice
b) Start patient on anti-hypertensives
c) Patient declining anti-hypertensives
d) Patient not yet stable on ART
e) Return to annual screening

This patient will continue to have their blood pressure checked during all subsequent visits. If the Clinician or nurse determines that the patient's blood pressure is normal and stable, they can return the patient to annual blood pressure screening by selecting the “return to annual screening” option on the BP management screen which will also come on all subsequent visits. At this point, the patient will only have their blood pressure checked after a year has elapsed.

If the clinician or nurse decides that a patient should start taking anti-hypertensives and the patient agrees, the patient will have their blood pressure checked at all subsequent visits and the BP management screen will appear on all subsequent visits. The HTN enhancement includes the ability to manage the anti-hypertensives on which the patient is on and capture the patients adherence to the specific anti-hypertensives on which there on.

In summary, the following are the cases in which the health care worker will interact with the HTN module in cases where the patient is above the age threshold:
1. Patient is above age and has not had their blood pressure checked before. This patient will have their blood pressure checked during vitals encounter and based on the outcome of this check the confirmatory blood pressure and BP management screens may come up.
2. Patient is on annual screening. This patient will have their blood pressure checked when a year has elapsed and the decision on whether to continue on annual screening or start screening at every visit will depend on the blood pressure measurement. 
3. Patient was started on anti-hypertensives. This patient will always have their blood pressure taken during Vitals encounter and the BP management screen and BP drug management screens will always.
4. Patient has had at least one confirmed high blood pressure measurement and is not on annual screening. This patient will have their blood pressure checked at each visit and the BP management screen will come up during each visit.


Using HTN with NART

a) Configuring HTN in NART
For users with administrative roles, there are three settings in NART that they can configure. These configurations can be found under the properties tab on the application dashboard. The first setting activates the HTN module within NART. This setting is set through the “Activate Hypertension Screening” button. This needs to be set only once and it applies to all system users there after.

The second setting is the age threshold for screening patients. This setting is found under the properties tab on the application dashboard and can be set using the “Set Hypertension Screening Age” button.

The last setting is for setting BP thresholds. This is used to define the thresholds at which a patients BP will be considered high. This setting is found under the properties tab on the application dashboard and can be set using the “Set Hypertension BP Thresholds” button.

b) Consulting with a patient
Once a patient has been registered/selected, there are several steps through which they go through. For new patients, the first step is clinic registration. This step gathers information about a patient history on ART if they have one. Following this encounter is the HIV reception encounter. This encounter gathers information on whether the patient is available on the day the encounter is happening and if they have a guardian present. 

Following the HIV Reception encounter, the patient goes through the Vitals encounter. At this stage, the patient will have their weight measured. Their height will be measured if they are less than 14 years or they do not have any record of their height. The Vitals encounter will be the first point at which the work-flow is affected by the HTN enhancement. If the patient is eligible for screening, their blood pressure will be measured at this point.

After the Vitals encounter, new patients will undergo the HIV staging encounter. Return patient will skip this stage and go through the HIV clinic consultation encounter. Patients who received drugs during the last visit will then go through the ART Adherence encounter. 

At this point depending on the BP measurement, the HTN module will become activate again or will be silent. If the patient had a high blood pressure reading, an alert will pop up notifying the nurse that the patient's initial blood pressure measurement was high. The nurse/clinician will be prompted to re-check the blood pressure and record it in the system. Depending on the patient's status, the BP management screen will come up based on the earlier described scenarios. 

Following the BP management screens, the patient will go through the Drug prescription, Drug dispensation and Appointment Management encounters. As earlier described, the system users will interact with the HTN module during the Vitals encounter and just before the Drug prescription encounter.

How to Setup 
To setup up the hypertension module, you will need to have a working and up to date version of the National-ART system. Once you have setup NART, you can then add the hypertension plugin.

1. Clone the hypertension module from git-hub: 
   git clone https://github.com/BaobabHealthTrust/module_hypertension.git
2. Create htn folder in NART vendor/plugins folder
   mkdir /var/www/National-ART/vendor/plugins/htn
3. Create a link in the newly created folder htn to the app folder of module_hypertension
   ln -s /var/www/module_hypertension/app/ /var/www/National-ART/vendor/plugins/htn/
