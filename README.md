# C-language-Project-EMS-
The Project is all about Employee Management System(EMS). This is my first project of c language. 
/* EMPLOYEE MANAGEMENT SYSTEM */
/* By SHIV MISTRY */

#include<stdio.h>
#include<conio.h>
#include<string.h>

int ComName(int cname); //company Name
int EMP(int employee); // Employee Details
int findsys(int search); // searching System
int deledata(int dedata); // delete file
int getallist(int gal); // get all data from the file

//employee structure
struct emp {
	char name[100];
	int ID;
	char depa[30];
	char gen[10];
	int Age;
	char doj[100];
};

// main Code
int main() {
	
	// LOGIN SYSTEM
	char Identifier[20];
	char MasterKey[16];
	
	printf("Enter Identifier: ");
	scanf("%s",Identifier);
	
	printf("Enter Masterkey: ");
	scanf("%s",MasterKey);
	
	if (strcmp(Identifier,"MX.DEV")==0 && strcmp(MasterKey,"mx@dev")==0) 
	{
		
		//LAYOUT
		printf("\n\tYou Logged Successfully Congrulations♡♡");	
	printf("\n\tYou Can Access The Employee Management System");
	printf("\n \n1.Company Name \n2.Employee Add \n3.Search Employee \n4.Delete Data \n5.Get All List \n6.Clear Screen \n7.Exit\n");
	printf("\n-------------------------------------------------------\n");
	
		while(1) {
			
			int choice;
			printf("Enter Choice: ");
			scanf("%d",&choice);
			
			switch (choice) {
				
				case 1:
				ComName(choice);
				break;
				
				case 2:
				EMP(choice);
				break;
				
				case 3:
				findsys(choice);
				break;
				
				case 4:
				deledata(choice);
				break;
				
				case 5:
				getallist(choice);
				break;
				
				case 6:
				clrscr();
				break;
				
				case 7:
				return 0;
				break;
				
				default:
				printf("\n \tEnter Value is not avilable in Menu Sorry");
			} // switch statement close
		} // while statement close
	
	
	} // if statement close
	
	else {
		printf("\n\n \tError in Login??????????");
		printf("\n\n \tYou Can't Access the System, Podaaa¤¤");
	} // else statement for not login
	return 0;
}

// 1. Company Name
int ComName(int cname) {
	
	char Cname[100];
	FILE *cfp;
	
	printf("Enter Company Name: ");
	getchar();
	fgets(Cname, sizeof(Cname), stdin);
	
	cfp = fopen("EmployeeData.Dat","w");
	
	fputs(Cname,cfp);
	fclose(cfp);
	return 0;
}

//2.Employee Add
int EMP(int employee) {

	FILE *efp;
	char add[10];
	
	efp = fopen("EmployeeData.txt","ab");
	struct emp e;
	
	fputs("\t \t  EMPLOYEE DETAILS: ",efp);
	fputs("\t -------------------------------------------------------------",efp);
	
	do {
		
		printf("\nEnter Name: ");
		getchar();
		fgets(e.name,sizeof(e.name),stdin);
		
		printf("Enter Employee ID: ");
		scanf("%d",&e.ID);
		
		printf("Enter Department: ");
		getchar();
		fgets(e.depa, sizeof(e.depa), stdin);
		
		printf("Enter Gender: ");
		scanf("%s",e.gen);
		
		printf("Enter Age: ");
		scanf("%d",&e.Age);
		
		printf("Enter Date of Joing: ");
		getchar();
		fgets(e.doj, sizeof(e.doj),stdin);
		
		fprintf(efp,"\nName: %s",e.name);
		fprintf(efp,"ID: %d",e.ID);
		fprintf(efp,"\nDepartment: %s",e.depa);
		fprintf(efp,"Gender: %s",e.gen);
		fprintf(efp,"\nAge: %d",e.Age);
		fprintf(efp,"\nDate of Joing: %s",e.doj);
		
		printf("\n Add Another Employee? (yes/no): ");
		scanf("%s",add);
	} while ( strcmp(add,"yes")==0 || strcmp(add,"YES")==0 || strcmp(add,"Yes")==0);
		
	fclose(efp);
	return 0;
}


//3.finding System
int findsys(int search) {
	
	FILE *fsfp;
	char Sname[100];
	char find[420];
	
	printf("Enter Name which you find: ");
	getchar();
	fgets(Sname,sizeof(Sname),stdin);
	
	fsfp = fopen("EmployeeData.txt","r");
	
	if (fsfp == NULL ) {
		printf("\n \tNot Found!!!");
		return 1;
	}
	
	while (fgets(find,sizeof(find),fsfp) != NULL ) {
		
		if (strstr(find,Sname) != NULL ) {
			printf("\t \nFound!!!");
			printf("%s",find);
			
			for (int i=0; i<5; i++) {
				if (fgets(find,sizeof(find),fsfp) != NULL) {
					printf("%s",find);
				}
				//break;
			}
		}
	}
	fclose(fsfp);
	return 0;
}


//4.Delete DATA FILE
int deledata(int dedata) {
	remove("EmployeeData.txt");
	printf("\n \tFile Delete Successfully \n");
	return 0;
}


//5.Get all the details of FILE
int getallist(int gal) {
	
	FILE *geta;
	char list[400];
	
	geta = fopen("EmployeeData.txt","r");
	
	if (geta == NULL ) {
		printf("FILE NOT FOUND!!");
		return 1;
	}
	
	while (fgets(list,sizeof(list),geta) != NULL ) {
		printf("%s",list);
	}
	
	fclose(geta);
	return 0;
}
