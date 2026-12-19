# p-11
/* WACP to demonstrate string functions */
#include<stdio.h>
#include<string.h>
int main()
{
    char str1[50],str2[50],copy[50];
    int choice,cmp;
    printf("enter string 1:");
    fgets(str1,sizeof(str1),stdin);
    str1[strcspn(str1,"\n")]='\0';
    printf("enter string 2:");
    fgets(str2,sizeof(str2),stdin);
    str2[strcspn(str2,"\n")]='\0';
    while(1)
    {
        printf("choose your option\n");
        printf("1.length\n2.compare\n3.copy\n4.concat\n");
        scanf("%d",&choice);
        if(choice==1)
        {
            printf("length is %zu\n",strlen(str1));
        }
        else if(choice==2)
        {
            cmp=strcmp(str1,str2);
            if(cmp==0)
                printf("strings are equal\n");
            else if(cmp<0)
                printf("string 1 is smaller\n");
            else
                printf("string 1 is greater\n");
        }
        else if(choice==3)
        {
            strcpy(copy,str1);
            printf("copied string is %s\n",copy);
        }
        else if(choice==4)
        {
            strcat(str1,str2);
            printf("concatenated string is %s\n",str1);
        }
        else
        {
            break;
        }
    }
    return 0;
}
output:
enter string 1:good
enter string 2:morning
choose your option
1.length
2.compare
3.copy
4.concat
1
length is 4
choose your option
1.length
2.compare
3.copy
4.concat
5
