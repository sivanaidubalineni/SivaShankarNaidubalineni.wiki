Creating an LWC Component to Pass Data Between Unrelated Components



In this document, we will explore how to create a Lightning Web Component (LWC) that facilitates the passing of data between unrelated components in Salesforce. This is a common requirement in Salesforce development, where components may need to communicate without a direct parent-child relationship. We will utilize the Lightning Message Service (LMS) to achieve this functionality.



Abstract



This document outlines the steps to create a Lightning Web Component that can send and receive messages between unrelated components using the Lightning Message Service. We will cover the setup of the message channel, the creation of the components, and the implementation of the necessary JavaScript and HTML code to enable data communication.



Step 1: Create a Message Channel



First, we need to create a message channel that will serve as the medium for communication between the components.







In your Salesforce project, create a new folder named messageChannels.



Inside this folder, create a new file named dataMessageChannel.xml with the following content:





<?xml version="1.0" encoding="UTF-8"?>

<messageChannel xmlns="http://soap.sforce.com/2006/04/metadata">

   <apiVersion>52.0</apiVersion>

   <masterLabel>Data Message Channel</masterLabel>

   <description>Channel for passing data between unrelated components</description>

</messageChannel>









Deploy the message channel to your Salesforce org.



Step 2: Create the Sender Component



Next, we will create a component that will send data through the message channel.







Create a new LWC component named dataSender.



In the dataSender.js file, implement the following code:





import { LightningElement } from 'lwc';

import { publish, MessageContext } from 'lightning/messageService';

import DATA_MESSAGE_CHANNEL from '@salesforce/messageChannel/dataMessageChannel__c';



export default class DataSender extends LightningElement {

   message = '';



   @wire(MessageContext)

   messageContext;



   handleInputChange(event) {

       this.message = event.target.value;

   }



   sendMessage() {

       const message = {

           data: this.message

       };

       publish(this.messageContext, DATA_MESSAGE_CHANNEL, message);

   }

}









In the dataSender.html file, add the following markup:





<template>

   <lightning-input label="Enter Message" value={message} onchange={handleInputChange}></lightning-input>

   <lightning-button label="Send Message" onclick={sendMessage}></lightning-button>

</template>





Step 3: Create the Receiver Component



Now, we will create a component that will receive data from the message channel.







Create a new LWC component named dataReceiver.



In the dataReceiver.js file, implement the following code:





import { LightningElement, wire } from 'lwc';

import { subscribe, MessageContext } from 'lightning/messageService';

import DATA_MESSAGE_CHANNEL from '@salesforce/messageChannel/dataMessageChannel__c';



export default class DataReceiver extends LightningElement {

   receivedMessage = '';



   @wire(MessageContext)

   messageContext;



   connectedCallback() {

       this.subscribeToMessageChannel();

   }



   subscribeToMessageChannel() {

       subscribe(this.messageContext, DATA_MESSAGE_CHANNEL, (message) => {

           this.handleMessage(message);

       });

   }



   handleMessage(message) {

       this.receivedMessage = message.data;

   }

}









In the dataReceiver.html file, add the following markup:





<template>

   <div>

       <h2>Received Message:</h2>

       <p>{receivedMessage}</p>

   </div>

</template>





Step 4: Use the Components in an App



Finally, you can use both components in a parent component or an app to see them in action.







Create a new LWC component named appContainer.



In the appContainer.html file, add the following markup:





<template>

   <c-data-sender></c-data-sender>

   <c-data-receiver></c-data-receiver>

</template>





Conclusion



By following the steps outlined in this document, you have successfully created a Lightning Web Component that allows for the passing of data between unrelated components using the Lightning Message Service. This approach enhances the modularity and reusability of your components in Salesforce applications.