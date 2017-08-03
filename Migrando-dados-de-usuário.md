## Migradando dados de usuário

### Adicionando a configuração
Ao fazer o login no Connect, você pode predispor dados do cliente com a classe `TempProfile`, adicionando-a a configuração, da seguinte forma:

`config.setTempProfile(new TempProfile(PersonalData personalData, List<Vehicle> vehicles, List<Address> addresses, List<Phone> phones, List<Document> documents, List<Email> emails))`

### Criação da classe

A classe `TempProfile` é criada a partir de diversas outras.  São elas:

`PersonalData(String country, String birthdate, int dependentCount, String genderType)`

`Vehicle(String licensePlate, String licensePlateCity, String licensePlateState, String licensePlateCountry)`

`Address(String street, String number, String complement, String addressType, String district, String city, String state, String zipCode, String addressReference, String country)`

`Phone(String phoneType, String fullNumber)`

`Document(String documentType, String documentNumber)`

`Email(String address)`

Um exemplo de criação dessa classe é dado abaixo:

```
private TempProfile feedTempProfile(){
        PersonalData personalData = new PersonalData("BR", "12/05/1997", 2, "masculine");

        Vehicle vehicle =new Vehicle("BBB 1234", null, "RJ", "BR");
        List<Vehicle> vehicles = new ArrayList<>();
        vehicles.add(vehicle);

        Address address = new Address("Rua Sem nome", "200", "ap 101", "work", "Ipanema", "Rio de Janeiro", "RJ", "22220-000", "perto do banco", "brasil");
        List<Address> addresses = new ArrayList<>();
        addresses.add(address);

        Phone phone = new Phone("mobile", "+5521998766574");
        List<Phone> phones = new ArrayList<>();
        phones.add(phone);

        Document document = new Document("cpf", "23989146408");
        List<Document> documents = new ArrayList<>();
        documents.add(document);

        Email email = new Email("connect@gmail.com");
        List<Email> emails = new ArrayList<>();
        emails.add(email);
        return new TempProfile(personalData, vehicles, addresses, phones, documents, emails);
    }
```