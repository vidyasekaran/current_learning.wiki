file:///E:/techbooks/REST%20API%20Design%20Rulebook%20(%20PDFDrive%20).pdf

Excerpts of book REST API rule book is below.




https://www.youtube.com/watch?v=_YlYuNMTCc8 - experts below
API - a function that external people can call, and it is just a contract not how you are going to do it but what it is doing to do.

API have function name, parameters, return type and exceptions it can throw.

List<Admin> getAdmin(String groupId)

error - group doesnot exist / group is deleted.
returns List of Admins if all goes well.

Check list
----------

1. What it do example getAdmin
2. What do i need to pass as input (ex: groupId)
3. Naming is important as to what api returns
4. don't take additional parameters unless absoulely necessary - taking additional param might change action. If additional parameters will avoid
invoking multiple functions then its forgivable.
5. Give what is expected not more
6. while thinking about exceptions think about the responsiblity of our service and what exceptions are expected.
we need to define the name of the function based on action it does


POST  www.gkcstech/chat-messaging/admin/v1
GET   www.gkcstech/chat-messaging/admin/v1/groupId="123"

filter condition
----------------

{
    "groupID":123
}

where is this api call going  - www.gkcstech.
model - chat-messaging that contains function like admin
functions to call - admin
version - v1


HTTPVerb  - routing/domain/version